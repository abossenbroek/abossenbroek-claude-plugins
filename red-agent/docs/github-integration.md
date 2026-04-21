# GitHub Integration Guide

Complete guide for integrating red-agent with GitHub Actions for automated code review and fixes.

## Table of Contents

- [Overview](#overview)
- [Basic Setup](#basic-setup)
- [Two Integration Paths](#two-integration-paths)
- [GitHub Actions Workflows](#github-actions-workflows)
- [Automated Fix Workflows](#automated-fix-workflows)
- [PR Review Automation](#pr-review-automation)
- [Alternative: Direct CLI (Path B)](#alternative-direct-cli-path-b)
- [Security Considerations](#security-considerations)
- [Advanced Patterns](#advanced-patterns)
- [Best Practices](#best-practices)
- [Troubleshooting](#troubleshooting)

## Overview

Red-agent can integrate with GitHub Actions to automate adversarial review of every pull request. You can:

- Scan PRs with `quick`, `standard`, or `deep` analysis modes
- Post findings as PR comments
- Gate merges on severity
- Apply automated fixes via the fix orchestrator under a policy file

All patterns in this guide target red-agent **v1.5.1 or later** and [Claude Code](https://code.claude.com) **v2.x**.

## Basic Setup

### Prerequisites

On your local machine:

```bash
# Install Claude Code
npm install -g @anthropic-ai/claude-code

# Install GitHub CLI
brew install gh  # macOS
# or: apt-get install gh  # Linux

gh auth login
```

### Installing red-agent

Add the marketplace and install the plugin. These are Claude Code slash commands (run them from inside `claude`):

```
/plugin marketplace add abossenbroek/abossenbroek-claude-plugins
/plugin install red-agent@abossenbroek-claude-plugins
```

Or from the shell (Claude Code v2.x+):

```bash
claude plugin install red-agent@abossenbroek-claude-plugins --scope project
```

Verify the plugin is available:

```bash
claude -p "/help" | grep redteam
# should list: redteam, redteam-w-fix, redteam-fix-orchestrator,
#              redteam-pr:staged, redteam-pr:working, redteam-pr:diff, redteam-pr:branch
```

The optional `jscpd` duplicate detector adds one extra attack vector. If you want it, `cd red-agent && npm install` once after checkout — otherwise skip.

## Two Integration Paths

There are two supported ways to run red-agent in GitHub Actions. Every workflow in this guide uses one of them.

### Path A: `anthropics/claude-code-action@v1` (recommended)

The official Anthropic action installs plugins from a marketplace you specify, then runs Claude with your prompt. Lowest setup, handles auth, plugin install, and PR interaction in one step.

- **Pros**: no CLI plumbing, handles session setup, supports `plugin_marketplaces` + `plugins` inputs.
- **Cons**: less control over output capture; Claude is the one invoking slash commands from a prompt.

### Path B: Direct CLI (`claude --bare --plugin-dir`)

Check out the repo, install the Claude Code CLI on the runner, and invoke it directly with `--plugin-dir` pointing at the plugin folder.

- **Pros**: predictable, explicit, easy to capture output to a file, no marketplace indirection.
- **Cons**: more YAML; subject to the headless-mode caveats for slash commands (see [Alternative: Direct CLI](#alternative-direct-cli-path-b)).

**Rule of thumb**: start with Path A. Drop to Path B only when you need strict output-file control or are running inside an environment the action doesn't support.

## GitHub Actions Workflows

### The GitHub worker pattern

All workflows below follow the same four-step shape:

1. **Check out** the repository into the runner (`actions/checkout@v4` with `fetch-depth: 0` so `main...HEAD` diffs work).
2. **Load red-agent**: via `claude-code-action@v1` inputs (Path A) or `--plugin-dir` (Path B).
3. **Run analysis** with a `/redteam-pr:*` command.
4. **Post results** (PR comment, issue, label, or merge gate).

### Prerequisites

One-time repository setup:

1. Install the Claude GitHub App: <https://github.com/apps/claude>. Grant it read/write on Contents, Pull requests, and Issues.
2. Add `ANTHROPIC_API_KEY` to repository secrets (Settings → Secrets and variables → Actions). Alternatively use AWS Bedrock or Google Vertex AI credentials; see [Claude Code GitHub Actions docs](https://code.claude.com/docs/en/github-actions).

### Workflow summary

| # | Workflow | Mode | Fixes | Use case |
|---|----------|------|-------|----------|
| 1 | Quick PR Scan | `quick` | none | Fast feedback, dev branches |
| 2 | Full PR Review | `standard` | none | Main/production PRs |
| 3 | Deep PR Audit | `deep` | none | Security-sensitive releases, manual |
| 4 | Quick + Auto-Fix | `quick` | policy-gated | Fast iteration, LOW-severity fixes |
| 5 | Full + Auto-Fix | `standard` | policy-gated | Thorough review with LOW/MEDIUM fixes |
| 6 | Progressive Auto-Fix | `standard` | staged | CRITICAL → HIGH → MEDIUM, tests between stages |

Fix gating for #4–6 is controlled by a repository-level [`.claude/fix-policy.yaml`](#fix-policy-file), not by CLI flags.

### 1. Quick PR Scan

**Use case**: development branches, small PRs, fast feedback.

```yaml
# .github/workflows/quick-pr-scan.yml
name: Quick PR Security Scan

on:
  pull_request:
    types: [opened, synchronize]

jobs:
  quick-scan:
    runs-on: ubuntu-latest
    permissions:
      pull-requests: write
      contents: read
    steps:
      - uses: actions/checkout@v4
        with:
          fetch-depth: 0

      - uses: anthropics/claude-code-action@v1
        with:
          anthropic_api_key: ${{ secrets.ANTHROPIC_API_KEY }}
          plugin_marketplaces: |
            https://github.com/abossenbroek/abossenbroek-claude-plugins.git
          plugins: |
            red-agent@abossenbroek-claude-plugins
          prompt: |
            Run: /redteam-pr:branch main...HEAD quick

            Post the full analysis output as a comment on PR #${{ github.event.pull_request.number }}.
            If any finding has "Severity: CRITICAL", also fail the check run with a brief explanation.
          claude_args: "--max-turns 15 --model claude-sonnet-4-6"
```

### 2. Full PR Review

**Use case**: PRs to protected branches; standard 5–6 vector analysis with basic grounding.

```yaml
# .github/workflows/full-pr-review.yml
name: Full PR Security Review

on:
  pull_request:
    types: [opened, synchronize]
    branches: [main, production]

jobs:
  full-review:
    runs-on: ubuntu-latest
    permissions:
      pull-requests: write
      contents: read
    steps:
      - uses: actions/checkout@v4
        with:
          fetch-depth: 0

      - uses: anthropics/claude-code-action@v1
        with:
          anthropic_api_key: ${{ secrets.ANTHROPIC_API_KEY }}
          plugin_marketplaces: |
            https://github.com/abossenbroek/abossenbroek-claude-plugins.git
          plugins: |
            red-agent@abossenbroek-claude-plugins
          prompt: |
            Run: /redteam-pr:branch main...HEAD standard

            Post the findings as a PR comment. Then:
            - Add label "blocked-critical-issues" and fail the check if any finding has Severity CRITICAL.
            - Add label "needs-security-review" if any finding has Severity HIGH.
          claude_args: "--max-turns 20 --model claude-sonnet-4-6"
```

### 3. Deep PR Audit

**Use case**: security-sensitive PRs, release branches, or on-demand. Triggered by label or manually — deep runs are expensive.

```yaml
# .github/workflows/deep-pr-audit.yml
name: Deep PR Security Audit

on:
  pull_request:
    types: [labeled]
  workflow_dispatch:

jobs:
  deep-audit:
    if: github.event_name == 'workflow_dispatch' || github.event.label.name == 'deep-audit'
    runs-on: ubuntu-latest
    permissions:
      pull-requests: write
      contents: read
      issues: write
    steps:
      - uses: actions/checkout@v4
        with:
          fetch-depth: 0

      - uses: anthropics/claude-code-action@v1
        with:
          anthropic_api_key: ${{ secrets.ANTHROPIC_API_KEY }}
          plugin_marketplaces: |
            https://github.com/abossenbroek/abossenbroek-claude-plugins.git
          plugins: |
            red-agent@abossenbroek-claude-plugins
          prompt: |
            Run: /redteam-pr:branch main...HEAD deep

            Post the audit as a PR comment.
            If any finding is CRITICAL or HIGH severity, open a tracking issue titled
            "Security findings from PR #${{ github.event.pull_request.number }}" with
            labels ["security", "from-audit"] and the audit text in the body.
          claude_args: "--max-turns 40 --model claude-opus-4-7"
```

## Automated Fix Workflows

### Fix policy file

The orchestrator in GitHub hook mode reads `.claude/fix-policy.yaml` from the repo root. It decides which severity levels auto-apply and at what implementation depth (`minimal`, `balanced`, or `comprehensive`), and which require human review (`skip`).

```yaml
# .claude/fix-policy.yaml
fix_policy:
  auto_fix:
    CRITICAL: "balanced"   # minimal | balanced | comprehensive
    HIGH: "minimal"
    MEDIUM: "minimal"
    LOW: "skip"
    INFO: "skip"
```

Commit this file to every repo where you enable the fix workflows. Change the values to tighten or loosen automation.

### How fix workflows invoke the orchestrator

The orchestrator only runs in hook-mode (auto, policy-driven) when one of:

- `CLAUDE_CODE_REMOTE=true` is set in the environment, or
- `--auto` is passed to `/redteam-fix-orchestrator`.

In hook mode the orchestrator creates **local commits only** — it does not push. The workflow must push explicitly after tests pass.

### 4. Quick + Auto-Fix

**Use case**: development branches, fast feedback, fixes only for the safest severities per your policy file.

```yaml
# .github/workflows/quick-autofix.yml
name: Quick Scan with Auto-Fix

on:
  pull_request:
    types: [labeled]  # e.g. apply a 'quick-fix' label

jobs:
  quick-fix:
    if: github.event.label.name == 'quick-fix'
    runs-on: ubuntu-latest
    permissions:
      pull-requests: write
      contents: write
    env:
      CLAUDE_CODE_REMOTE: "true"
    steps:
      - uses: actions/checkout@v4
        with:
          ref: ${{ github.head_ref }}
          token: ${{ secrets.GITHUB_TOKEN }}
          fetch-depth: 0

      - name: Configure git
        run: |
          git config user.name  "Red Agent Bot"
          git config user.email "red-agent@users.noreply.github.com"

      - uses: anthropics/claude-code-action@v1
        with:
          anthropic_api_key: ${{ secrets.ANTHROPIC_API_KEY }}
          plugin_marketplaces: |
            https://github.com/abossenbroek/abossenbroek-claude-plugins.git
          plugins: |
            red-agent@abossenbroek-claude-plugins
          prompt: |
            Run: /redteam-pr:branch main...HEAD quick
            Then run: /redteam-fix-orchestrator --auto

            Post the findings and the list of commits created as a PR comment.
            Do not push; the workflow will push.
          claude_args: "--max-turns 25 --model claude-sonnet-4-6"

      - name: Push fix commits (if any)
        run: |
          if git log origin/${{ github.head_ref }}..HEAD --oneline | grep -q .; then
            git push
          fi
```

The `.claude/fix-policy.yaml` for this workflow should mark everything above LOW as `skip`.

### 5. Full + Auto-Fix

**Use case**: standard review that fixes LOW and MEDIUM issues automatically, runs tests, rolls back on failure.

```yaml
# .github/workflows/full-review-autofix.yml
name: Full Review with Auto-Fix

on:
  pull_request:
    types: [labeled]  # e.g. apply an 'auto-fix' label

jobs:
  full-autofix:
    if: github.event.label.name == 'auto-fix'
    runs-on: ubuntu-latest
    permissions:
      pull-requests: write
      contents: write
    env:
      CLAUDE_CODE_REMOTE: "true"
    steps:
      - uses: actions/checkout@v4
        with:
          ref: ${{ github.head_ref }}
          token: ${{ secrets.GITHUB_TOKEN }}
          fetch-depth: 0

      - name: Configure git
        run: |
          git config user.name  "Red Agent Bot"
          git config user.email "red-agent@users.noreply.github.com"

      - name: Record starting commit
        id: start
        run: echo "sha=$(git rev-parse HEAD)" >> $GITHUB_OUTPUT

      - uses: anthropics/claude-code-action@v1
        with:
          anthropic_api_key: ${{ secrets.ANTHROPIC_API_KEY }}
          plugin_marketplaces: |
            https://github.com/abossenbroek/abossenbroek-claude-plugins.git
          plugins: |
            red-agent@abossenbroek-claude-plugins
          prompt: |
            Run: /redteam-pr:branch main...HEAD standard
            Then run: /redteam-fix-orchestrator --auto

            Post findings + list of fix commits as a PR comment.
            Do not push; the workflow handles push/rollback.
          claude_args: "--max-turns 30 --model claude-sonnet-4-6"

      - name: Run tests
        id: tests
        continue-on-error: true
        run: |
          if [ -f package.json ]; then npm test; fi

      - name: Rollback on test failure
        if: steps.tests.outcome == 'failure'
        run: |
          git reset --hard ${{ steps.start.outputs.sha }}

      - name: Push fixes if tests passed
        if: steps.tests.outcome == 'success'
        run: |
          if [ "$(git rev-parse HEAD)" != "${{ steps.start.outputs.sha }}" ]; then
            git push
          fi

      - name: Comment test result
        if: steps.tests.outcome == 'failure'
        uses: actions/github-script@v7
        with:
          script: |
            await github.rest.issues.createComment({
              owner: context.repo.owner,
              repo: context.repo.repo,
              issue_number: context.issue.number,
              body: "Automated fixes failed tests and were rolled back. Manual review required."
            });
```

Policy file should mark LOW and MEDIUM as a real tier (not `skip`); keep CRITICAL/HIGH at `skip` or stricter.

### 6. Progressive Auto-Fix

**Use case**: staged fixing by severity with a test gate between each stage.

The workflow swaps in three different policy files — one that only unlocks CRITICAL, one that adds HIGH, one that adds MEDIUM — running the orchestrator between each. Easier than juggling fake CLI flags and makes rollback granular.

```yaml
# .github/workflows/progressive-autofix.yml
name: Progressive Auto-Fix by Severity

on:
  pull_request:
    types: [labeled]  # apply 'progressive-fix'

jobs:
  progressive-fix:
    if: github.event.label.name == 'progressive-fix'
    runs-on: ubuntu-latest
    permissions:
      pull-requests: write
      contents: write
    env:
      CLAUDE_CODE_REMOTE: "true"
    strategy:
      matrix:
        stage:
          - { name: critical, file: .claude/fix-policy.critical.yaml }
          - { name: high,     file: .claude/fix-policy.high.yaml }
          - { name: medium,   file: .claude/fix-policy.medium.yaml }
      max-parallel: 1
      fail-fast: true
    steps:
      - uses: actions/checkout@v4
        with:
          ref: ${{ github.head_ref }}
          token: ${{ secrets.GITHUB_TOKEN }}
          fetch-depth: 0

      - name: Install per-stage fix policy
        run: cp ${{ matrix.stage.file }} .claude/fix-policy.yaml

      - name: Configure git
        run: |
          git config user.name  "Red Agent Bot"
          git config user.email "red-agent@users.noreply.github.com"

      - uses: anthropics/claude-code-action@v1
        with:
          anthropic_api_key: ${{ secrets.ANTHROPIC_API_KEY }}
          plugin_marketplaces: |
            https://github.com/abossenbroek/abossenbroek-claude-plugins.git
          plugins: |
            red-agent@abossenbroek-claude-plugins
          prompt: |
            Run: /redteam-pr:branch main...HEAD standard
            Then run: /redteam-fix-orchestrator --auto
            Post a PR comment titled "Stage: ${{ matrix.stage.name }}" with fix commits.
          claude_args: "--max-turns 25 --model claude-sonnet-4-6"

      - name: Test
        run: |
          if [ -f package.json ]; then npm test; fi

      - name: Push this stage's fixes
        run: |
          if git log origin/${{ github.head_ref }}..HEAD --oneline | grep -q .; then
            git push
          fi
```

Each per-stage policy file sets only that severity to a non-`skip` value, everything else to `skip`. Example for the HIGH stage:

```yaml
# .claude/fix-policy.high.yaml
fix_policy:
  auto_fix:
    CRITICAL: "skip"   # already handled in the 'critical' stage
    HIGH: "minimal"
    MEDIUM: "skip"
    LOW: "skip"
    INFO: "skip"
```

## PR Review Automation

### Adaptive review (pick mode by PR size)

```yaml
# .github/workflows/adaptive-review.yml
name: Adaptive PR Review

on:
  pull_request:
    types: [opened, synchronize]

jobs:
  review:
    runs-on: ubuntu-latest
    permissions:
      pull-requests: write
      contents: read
    steps:
      - uses: actions/checkout@v4
        with:
          fetch-depth: 0

      - id: mode
        run: |
          FILES=$(gh pr view ${{ github.event.pull_request.number }} --json files --jq '.files | length')
          if   [ "$FILES" -lt 5 ]; then echo "mode=quick"    >> $GITHUB_OUTPUT
          elif [ "$FILES" -lt 20 ]; then echo "mode=standard" >> $GITHUB_OUTPUT
          else echo "mode=deep" >> $GITHUB_OUTPUT
          fi
        env:
          GH_TOKEN: ${{ secrets.GITHUB_TOKEN }}

      - uses: anthropics/claude-code-action@v1
        with:
          anthropic_api_key: ${{ secrets.ANTHROPIC_API_KEY }}
          plugin_marketplaces: |
            https://github.com/abossenbroek/abossenbroek-claude-plugins.git
          plugins: |
            red-agent@abossenbroek-claude-plugins
          prompt: |
            Run: /redteam-pr:branch main...HEAD ${{ steps.mode.outputs.mode }}
            Post results as a PR comment, prefixed with "Adaptive review (${{ steps.mode.outputs.mode }} mode)".
          claude_args: "--max-turns 25 --model claude-sonnet-4-6"
```

### Merge gate

Block merge when CRITICAL findings exist; request security-team review for HIGH:

```yaml
# .github/workflows/review-gate.yml
name: Review Gate

on:
  pull_request:
    types: [opened, synchronize]

jobs:
  gate:
    runs-on: ubuntu-latest
    permissions:
      pull-requests: write
      checks: write
    steps:
      - uses: actions/checkout@v4
        with:
          fetch-depth: 0

      - uses: anthropics/claude-code-action@v1
        with:
          anthropic_api_key: ${{ secrets.ANTHROPIC_API_KEY }}
          plugin_marketplaces: |
            https://github.com/abossenbroek/abossenbroek-claude-plugins.git
          plugins: |
            red-agent@abossenbroek-claude-plugins
          prompt: |
            Run: /redteam-pr:branch main...HEAD standard

            Parse the findings. For each:
            - If Severity CRITICAL: add label "blocked-critical-issues",
              remove "ready-to-merge", fail the check.
            - If Severity HIGH: add label "needs-security-review" and
              comment "@security-team please review HIGH severity findings".
            - If neither: approve the PR with a short note.
          claude_args: "--max-turns 20 --model claude-sonnet-4-6"
```

## Alternative: Direct CLI (Path B)

When you need strict control of output capture, run the CLI directly. This uses `--bare --plugin-dir` to load red-agent from the checkout.

```yaml
# .github/workflows/pr-scan-cli.yml
name: PR Scan (direct CLI)

on:
  pull_request:
    types: [opened, synchronize]

jobs:
  scan:
    runs-on: ubuntu-latest
    permissions:
      pull-requests: write
      contents: read
    steps:
      - uses: actions/checkout@v4
        with:
          fetch-depth: 0

      - uses: actions/checkout@v4
        with:
          repository: abossenbroek/abossenbroek-claude-plugins
          ref: main
          path: .plugins

      - uses: actions/setup-node@v4
        with:
          node-version: '20'

      - run: npm install -g @anthropic-ai/claude-code

      - name: Run red-agent
        env:
          ANTHROPIC_API_KEY: ${{ secrets.ANTHROPIC_API_KEY }}
        run: |
          claude --bare --plugin-dir ./.plugins/red-agent \
            -p "/redteam-pr:branch main...HEAD standard" > analysis.md

      - uses: actions/github-script@v7
        with:
          script: |
            const fs = require('fs');
            const review = fs.readFileSync('analysis.md', 'utf8');
            await github.rest.issues.createComment({
              owner: context.repo.owner,
              repo: context.repo.repo,
              issue_number: context.issue.number,
              body: `## Red-agent review\n\n${review}`
            });
            if (/\bSeverity:\s*CRITICAL\b/i.test(review)) {
              core.setFailed("Critical finding detected");
            }
```

### Slash commands in `-p` mode

The Claude Code headless docs note that *user-invoked* skills like `/commit` are only available in interactive mode. Plugin-provided slash commands such as `/redteam-pr:branch` dispatch from `-p` when the plugin is loaded via `--plugin-dir`, but if you hit `unknown command` errors, rewrite the prompt descriptively:

```bash
claude --bare --plugin-dir ./.plugins/red-agent \
  -p "Use the red-agent plugin to analyze the diff between main and HEAD in standard mode and print the report." > analysis.md
```

Path A does not have this caveat — the action runs Claude in a managed session where plugin commands work normally.

## Security Considerations

### Protecting sensitive code paths

Deep-scan any PR that touches auth, crypto, or secrets handling:

```yaml
# .github/workflows/secure-review.yml
name: Secure Review

on:
  pull_request:
    types: [opened, synchronize]

jobs:
  review:
    runs-on: ubuntu-latest
    permissions:
      pull-requests: write
      contents: read
    steps:
      - uses: actions/checkout@v4
        with:
          fetch-depth: 0

      - id: sensitive
        run: |
          MATCHES=$(git diff --name-only origin/main...HEAD \
            | grep -E "(auth|security|crypto|password|secret)" || true)
          echo "files<<EOF" >> $GITHUB_OUTPUT
          echo "$MATCHES"  >> $GITHUB_OUTPUT
          echo "EOF"       >> $GITHUB_OUTPUT

      - if: steps.sensitive.outputs.files != ''
        uses: anthropics/claude-code-action@v1
        with:
          anthropic_api_key: ${{ secrets.ANTHROPIC_API_KEY }}
          plugin_marketplaces: |
            https://github.com/abossenbroek/abossenbroek-claude-plugins.git
          plugins: |
            red-agent@abossenbroek-claude-plugins
          prompt: |
            These PR files touch sensitive code paths:
            ${{ steps.sensitive.outputs.files }}

            Run: /redteam-pr:branch main...HEAD deep focus:information-leakage
            Post the findings and request a review from @security-team.
          claude_args: "--max-turns 35 --model claude-opus-4-7"
```

### Secret scanning

Pair red-agent's information-leakage focus with a dedicated secret scanner:

```yaml
# .github/workflows/secret-scan.yml
name: Secret Scanning

on:
  pull_request:
    types: [opened, synchronize]

jobs:
  scan:
    runs-on: ubuntu-latest
    permissions:
      pull-requests: write
      contents: read
    steps:
      - uses: actions/checkout@v4
        with:
          fetch-depth: 0

      - uses: trufflesecurity/trufflehog@main
        with:
          path: ./
          base: ${{ github.event.pull_request.base.sha }}
          head: ${{ github.event.pull_request.head.sha }}

      - uses: anthropics/claude-code-action@v1
        with:
          anthropic_api_key: ${{ secrets.ANTHROPIC_API_KEY }}
          plugin_marketplaces: |
            https://github.com/abossenbroek/abossenbroek-claude-plugins.git
          plugins: |
            red-agent@abossenbroek-claude-plugins
          prompt: |
            Run: /redteam-pr:branch main...HEAD deep focus:information-leakage
            Post findings as a PR comment.
          claude_args: "--max-turns 25 --model claude-sonnet-4-6"
```

## Advanced Patterns

### Multi-stage review pipeline

Chain quick → standard → deep, stopping early on blocking findings:

```yaml
# .github/workflows/multi-stage-review.yml
name: Multi-Stage Review

on:
  pull_request:
    types: [opened, synchronize]

jobs:
  stage-quick:
    runs-on: ubuntu-latest
    permissions: { pull-requests: write, contents: read }
    steps:
      - uses: actions/checkout@v4
        with: { fetch-depth: 0 }
      - uses: anthropics/claude-code-action@v1
        with:
          anthropic_api_key: ${{ secrets.ANTHROPIC_API_KEY }}
          plugin_marketplaces: |
            https://github.com/abossenbroek/abossenbroek-claude-plugins.git
          plugins: |
            red-agent@abossenbroek-claude-plugins
          prompt: |
            Run: /redteam-pr:branch main...HEAD quick
            Post the findings; fail if any CRITICAL severity.

  stage-standard:
    needs: stage-quick
    runs-on: ubuntu-latest
    permissions: { pull-requests: write, contents: read }
    steps:
      - uses: actions/checkout@v4
        with: { fetch-depth: 0 }
      - uses: anthropics/claude-code-action@v1
        with:
          anthropic_api_key: ${{ secrets.ANTHROPIC_API_KEY }}
          plugin_marketplaces: |
            https://github.com/abossenbroek/abossenbroek-claude-plugins.git
          plugins: |
            red-agent@abossenbroek-claude-plugins
          prompt: "Run: /redteam-pr:branch main...HEAD standard — post findings."

  stage-deep:
    needs: stage-standard
    if: contains(github.event.pull_request.labels.*.name, 'critical-pr')
    runs-on: ubuntu-latest
    permissions: { pull-requests: write, contents: read }
    steps:
      - uses: actions/checkout@v4
        with: { fetch-depth: 0 }
      - uses: anthropics/claude-code-action@v1
        with:
          anthropic_api_key: ${{ secrets.ANTHROPIC_API_KEY }}
          plugin_marketplaces: |
            https://github.com/abossenbroek/abossenbroek-claude-plugins.git
          plugins: |
            red-agent@abossenbroek-claude-plugins
          prompt: "Run: /redteam-pr:branch main...HEAD deep — post findings."
```

### Scheduled audits

Weekly deep audit of `main`:

```yaml
# .github/workflows/scheduled-audit.yml
name: Weekly Security Audit

on:
  schedule:
    - cron: '0 9 * * 1'
  workflow_dispatch:

jobs:
  audit:
    runs-on: ubuntu-latest
    permissions:
      contents: read
      issues: write
    steps:
      - uses: actions/checkout@v4
        with:
          fetch-depth: 0

      - uses: anthropics/claude-code-action@v1
        with:
          anthropic_api_key: ${{ secrets.ANTHROPIC_API_KEY }}
          plugin_marketplaces: |
            https://github.com/abossenbroek/abossenbroek-claude-plugins.git
          plugins: |
            red-agent@abossenbroek-claude-plugins
          prompt: |
            Run: /redteam-pr:branch HEAD~50...HEAD deep

            Open a tracking issue titled "Weekly security audit — <today's date>",
            labels ["security", "audit"], with the full report in the body.
          claude_args: "--max-turns 50 --model claude-opus-4-7"
```

## Best Practices

### DO

- Run `quick` during development, `standard` on protected-branch PRs, `deep` on release branches.
- Commit a `.claude/fix-policy.yaml` alongside any auto-fix workflow so gating is reviewable.
- Always run tests before pushing auto-applied fixes; roll back on failure.
- Use labels to gate expensive modes (`deep-audit`, `auto-fix`, `progressive-fix`).
- Require human review for auth/crypto/database-migration changes, even when automation says "clean."

### DON'T

- Don't auto-fix in workflows without a fix-policy file — the orchestrator will refuse.
- Don't run `deep` on every commit; it is significantly slower and more expensive than `standard`.
- Don't push directly from inside the orchestrator — it intentionally creates only local commits, so a separate push step can gate on tests.
- Don't pass flags the orchestrator does not recognize (e.g. `--severity`, `--complexity`, `--mode github`, `--safe-mode`). Gating lives in the policy file and the `CLAUDE_CODE_REMOTE` env. Available options are `--auto`, `--max-parallel=N`, `--commit-strategy=per-fix|per-phase`.

## Troubleshooting

See [Usage Guide — Troubleshooting](./usage-guide.md#troubleshooting) for common issues (plugin not found, slash command not recognized, rate limits, policy-file validation errors).

Most GitHub Actions failures fall into three buckets:

1. `/redteam-pr:branch` reports "branch spec invalid" → the branch comparison needs `...` (three dots), not a single branch name. Correct: `main...HEAD`.
2. Plugin not loaded → check `plugin_marketplaces:` URL ends in `.git` and `plugins:` matches the marketplace name (`red-agent@abossenbroek-claude-plugins`).
3. Auto-fix did nothing → either no finding matched the policy, `CLAUDE_CODE_REMOTE` was not set, or `.claude/fix-policy.yaml` is missing/malformed.

## Next Steps

- [Usage Guide](./usage-guide.md) — every slash command and its arguments
- [Attack Taxonomy](./attack-taxonomy.md) — what each risk category means
- [Fix Orchestrator Guide](./fix-orchestrator.md) — policy file schema and fix workflow
- [jscpd Security Notes](./jscpd-security.md) — optional duplicate-detection vector
