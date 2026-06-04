# CLAUDE.md — claude-agents (Org Level)

## What this repo is
Org-level repository for the Agentic Orchestration Framework (AOF).
Contains Claude Code sub-agent definitions, org-level memory, and shared frontend skills.

## Two-repo architecture
- `claude-agents` (this repo) — agent definitions + org memory + skills
- `front-claude-poc` (and future project repos) — application code + GitHub Actions workflows

## How this repo is consumed
GitHub Actions workflows clone this repo before invoking Claude Code:
```yaml
- name: Setup Claude agents
  run: |
    git clone https://github.com/personal-adf/claude-agents /tmp/claude-agents
    mkdir -p .claude/agents
    cp /tmp/claude-agents/agents/*.md .claude/agents/
    echo "CLAUDE_MEMORY_PATH=/tmp/claude-agents/memory" >> $GITHUB_ENV
```
After this step, Claude Code running in the project repo finds agent definitions in `.claude/agents/`
and reads org memory via the `CLAUDE_MEMORY_PATH` env var.

## Directory structure
```
claude-agents/
├── agents/                  ← Claude Code sub-agent definitions
│   ├── orchestrator.md
│   ├── pre-orchestrator.md
│   ├── architect.md
│   ├── frontend-architect.md
│   ├── frontend-ui.md
│   ├── frontend-data.md
│   ├── frontend-forms.md
│   ├── frontend-realtime.md
│   ├── frontend-test.md
│   ├── frontend-security.md
│   ├── spec-reconciler.md
│   ├── spec-acceptance.md
│   └── memory-curator.md
├── memory/
│   ├── index.md             ← Lightweight index — all agents read this first (Step 0)
│   └── entries/             ← One file per validated learning (FE-NNN.md, ORG-NNN.md)
└── skills/
    └── frontend/            ← Reusable Claude Code slash commands
        └── */SKILL.md
```

## Agent domains

| Domain | Agents |
|---|---|
| Spec creation | `pre-orchestrator` |
| Orchestration | `orchestrator`, `architect`, `frontend-architect` |
| Implementation | `frontend-ui`, `frontend-data`, `frontend-forms`, `frontend-realtime` |
| Quality | `frontend-test`, `frontend-security` |
| Spec verification | `spec-reconciler`, `spec-acceptance` |
| Memory | `memory-curator` |

## Memory domains
- `FE` — frontend-specific (components, forms, state, API client) — shared across all projects
- `ORG` — org-wide (policies, security, conventions) — shared across all projects
- `PJ` — project-specific — lives in the project repo at `.github/memory/`, NOT here

## Memory Step 0 (standard pattern for all agents)
Every agent loads memory as its first action:
1. Read `$CLAUDE_MEMORY_PATH/index.md` (local clone — use `Read` tool)
2. Identify entries with relevant topics (max 3)
3. Read those entry files from `$CLAUDE_MEMORY_PATH/entries/`
4. Read `{project}/.github/memory/index.md` for PJ entries (skip if absent)
5. PJ entries take precedence over FE/ORG on the same topic
6. All memory entries take precedence over the ADO wiki

## Memory write flow
Entries are never written directly. They go through the approved flow:
- **Option B**: Dev adds `memory:extract` label to closed issue → workflow creates curator issue → `memory-curator` agent proposes entries → dev approves → `commit-memory.yml` writes to this repo via GitHub API
- **Option C**: Dev comments `/memory [DOMAIN] title | topics | content` on any issue → `commit-memory.yml` writes immediately

## Skills
Skills are Claude Code slash commands (frontmatter: `name` + `description`).
They use the `ado` MCP server for wiki reads — ensure `ado` MCP is configured in the project's `.claude/settings.json`.

## Absolute rules (all agents)
- No agent writes application code except the 6 specialist agents
- No agent calls GitHub REST/GraphQL API directly — all API calls go through GitHub Actions workflows
- `orchestrator` only invokes `architect` and `frontend-architect` as sub-agents — never specialist agents
- `memory-curator` only posts proposal comments — never commits files directly
- `pre-orchestrator` only writes `.github/spec-output/issue-N.md` — no other file writes

## What NOT to modify unless explicitly asked
- `memory/entries/` — only written through the approved memory write flow
- `agents/` — changes affect all projects and all agents consuming this repo
