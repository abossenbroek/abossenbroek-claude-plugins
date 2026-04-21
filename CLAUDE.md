# Claude Code Plugins Repository

A collection of Claude Code plugins. Schema validation is delegated to Claude Code itself via `claude plugin validate` — there is no in-repo validation infrastructure.

**Plugins**: See `red-agent/CLAUDE.md` and `context-engineering/CLAUDE.md` for plugin-specific documentation.

## Critical Rules

### 1. Validate Plugins Before Commit

```bash
claude plugin validate ./red-agent
claude plugin validate ./context-engineering
claude plugin validate .
```

**Why**: Claude Code's runtime validator is the authoritative check. Run it before pushing to avoid CI noise.

### 2. Run Pre-commit Before Suggesting Completion

```bash
uv run pre-commit run --all-files
```

**Why**: Pre-commit catches ruff violations, JSON errors, and npm integrity issues.

### 3. Never Commit Without Verification

Before any commit:
1. Run `claude plugin validate` on the modified plugin
2. Run pre-commit (fixes auto-fixable issues)
3. Stage only intended files

---

## Development Workflow

### Setup

```bash
# Install dependencies (creates .venv automatically)
uv sync --all-extras

# Verify setup
uv run pre-commit run --all-files
```

### Git Workflow

This repo uses feature branches. Main branch is protected.

```bash
# Create feature branch
git checkout -b feature/description

# Make changes, run validation, then commit
git add <files>
git commit -m "feat(plugin): description"

# Push and create PR
git push -u origin feature/description
gh pr create --title "Title" --body "Description"

# Wait for CI to pass
gh pr checks --watch
```

**After Creating/Updating PR - ALWAYS Verify CI**:

```bash
gh pr checks --watch       # Watch CI in real-time
gh pr checks               # Check status
gh pr checks --web         # Open Actions page in browser
```

**CRITICAL**: Never consider a PR "complete" until CI passes.

**Conventional Commit Types**:
- `feat(plugin)`: New features, new agents, architectural improvements
- `fix(plugin)`: Bug fixes
- `refactor(plugin)`: Code restructuring without behavior change
- `docs(plugin)`: README/changelog updates only
- `chore(plugin)`: Dependency updates, config changes

**IMPORTANT**: Agent/prompt changes are `feat` or `fix`, NOT `docs`. Markdown files in `agents/`, `coordinator-internal/`, `commands/` are executable code, not documentation.

---

## Code Standards

### Python

| Rule | Enforcement |
|------|-------------|
| Python 3.12+ | `pyproject.toml` requires-python |
| Type hints on all functions | ruff PLR rules |
| No unused imports/variables | ruff F rules |
| Modern syntax (match, \|, etc.) | ruff UP rules |
| 88 character line length | ruff format |

### Ruff Configuration

See `pyproject.toml`. Key rules: `E`, `W`, `F`, `I`, `B`, `UP`, `PL`, `ARG`, `SIM`.

---

## Directory Structure

```
.
├── .claude-plugin/               # Marketplace manifest
│   └── marketplace.json          # Plugin registry for this repo
├── .claude/                      # Claude Code settings
│   └── settings.local.json       # Allowed permissions
├── red-agent/                    # Red team analysis plugin (see red-agent/CLAUDE.md)
│   ├── .claude-plugin/plugin.json
│   ├── agents/                   # Entry coordinators (firewall boundary)
│   ├── coordinator-internal/     # Sub-agents (isolated from main session)
│   ├── commands/                 # Slash commands
│   └── skills/                   # Reusable skill definitions
├── context-engineering/          # Context optimization plugin (see context-engineering/CLAUDE.md)
│   ├── .claude-plugin/plugin.json
│   ├── agents/                   # Entry coordinators (firewall boundary)
│   ├── coordinator-internal/     # Sub-agents + phase executors
│   ├── commands/                 # Slash commands
│   ├── scripts/                  # State/cache management CLIs
│   └── skills/                   # Reusable skill definitions
├── scripts/                      # Repo-level utility scripts (npm integrity)
└── tests/                        # pytest test suite (non-validation tests only)
```

**Note**: For plugin-specific architecture, commands, and patterns, refer to the respective `CLAUDE.md` files.

### Key Files

| File | Purpose |
|------|---------|
| `pyproject.toml` | Dependencies, ruff config, pytest config |
| `.pre-commit-config.yaml` | Pre-commit hooks (formatting, npm security) |
| `scripts/verify_npm_integrity.py` | SHA-512 integrity check for npm packages |
| `*/CLAUDE.md` | Plugin-specific documentation |

---

## Common Workflows

### Fix a Failing Pre-commit

```bash
# See what's wrong
uv run pre-commit run --all-files

# Auto-fix ruff issues (most violations)
uv run ruff check --fix .
uv run ruff format .

# Re-run to verify
uv run pre-commit run --all-files
```

**Common Auto-Fixable Issues**: unused imports (F401), trailing commas (COM812), import sorting (I001), whitespace (W291, W293).

**Requires Manual Fix**: long lines (E501), complex logic (PLR0912, C901).

### Add a New Plugin

1. Create directory: `new-plugin/`
2. Create manifest: `new-plugin/.claude-plugin/plugin.json`
3. Add to marketplace: `.claude-plugin/marketplace.json`
4. Validate: `claude plugin validate ./new-plugin`

---

## Decision Framework

### Should I spawn an agent with Task tool?

**YES - Spawn agents to prevent context pollution when:**
- Task requires multiple files/rounds of analysis
- Task has independent sub-tasks that can be parallelized
- Task involves complex multi-step workflows
- You're implementing a plan with compartmentalized fixes

**NO - Work directly when:**
- Task is a single straightforward edit
- You have all context needed in current session
- Task requires tight iteration/debugging loop

**Pattern**: Main session = thin orchestrator, agents = focused workers with minimal context.

### Should I break this into phases with multiple agents?

**YES - Use phase-based orchestration when:**
- Task has 5+ file modifications across different conceptual areas
- Clear sequential dependencies (Phase A must complete before Phase B)
- Significant parallelization opportunity (multiple independent sub-tasks)

**NO - Use simpler approaches when:**
- Task has 1-4 related file modifications
- Single agent can handle the full context

**Phase-Based Pattern**:
```
Main Session (Orchestrator)
  ↓
Spawn Phase 1 (blocking) → Spawn Phases 2-5 (parallel)
```

### Am I unsure about a schema field?

Check `sdk-tools.d.ts` in the Claude Code package for tool schemas. For plugin/marketplace schemas, run `claude plugin validate`.

---

## Plugin Development Notes

### Claude Code Plugin Structure

Plugins consist of:
- `plugin.json`: Manifest with commands, agents, skills
- `commands/`: Slash commands (`.md` files, YAML frontmatter)
- `agents/`: Agents launchable via Task tool (`.md` files, YAML frontmatter)
- `skills/`: Reusable skills (`SKILL.md` files, YAML frontmatter)

### Schema Validation

Claude Code provides `claude plugin validate` as the authoritative validator:

```bash
claude plugin validate ./red-agent
claude plugin validate .                # Validate marketplace
```

**Schema patterns discovered via validation:**
- Marketplace description: Use `metadata.description`, not top-level `description`
- Agent paths: Must be `.md` files (directories not supported)
- Commands: Object with `source` property or array of paths
- No `$schema` key in marketplace.json or plugin.json

### Frontmatter Requirements (v2.1+)

All markdown files (agents, commands, skills) should include YAML frontmatter:

```yaml
---
description: "One-sentence description"
tools:
  - Task
whenToUse:
  - "trigger phrase"
---
```

`description` is warned on if missing. `tools` and `whenToUse` are optional.

---

## Agent Orchestration Patterns

### Parallel Agent Spawning

```python
# CORRECT - Multiple agents in one message (parallel)
"I'll spawn 3 agents in parallel"
<Task for fix-1>
<Task for fix-2>
<Task for fix-3>

# WRONG - Sequential spawning (slower)
"Let me spawn agent 1"
<Task for fix-1>
[wait for response]
"Now agent 2"
<Task for fix-2>
```

### Multi-Agent Orchestration for Complex Multi-Phase Tasks

**Pattern**: Orchestrator → Phase Agents → File Agents

1. **Orchestrator Agent** (main session): Thin coordinator that spawns phase agents, monitors for permission blocks, aggregates results.
2. **Phase Agents**: One per independent phase. Each phase spawns its own file-specific agents. Phases with dependencies run sequentially; parallel phases spawn together.
3. **File Agents**: One per file modification. Spawn in parallel within each phase.

**Permission Handling**:
1. Check `.claude/settings.local.json` for pre-approved permissions before alerting the user.
2. Only alert if permission is NOT in `allowedToolPatterns`.
3. If blocked by a new permission: report which agent/phase, which file/operation, and the required permission pattern.

---

## Quick Reference

```bash
# Install/update dependencies
uv sync --all-extras

# Validate plugins
claude plugin validate ./red-agent
claude plugin validate ./context-engineering
claude plugin validate .

# Run pre-commit
uv run pre-commit run --all-files

# Fix ruff issues
uv run ruff check --fix . && uv run ruff format .

# Create commit
git add <files> && git commit -m "feat(plugin): description"

# Push and create PR
git push && gh pr create
```
