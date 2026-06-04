# Migration Guide — GitHub Copilot Cloud Agent → Claude Code

Reference for all agent migrations. Every agent rewrite must follow these mappings.

---

## Architecture changes summary

| Concern | Copilot model | Claude Code model |
|---|---|---|
| Execution environment | GitHub's managed cloud sandbox | GitHub Actions runner (ubuntu-latest) |
| Agent trigger | Issue assigned via GraphQL `agentAssignment` | `claude -p "..." --agent {name}` in GHA workflow |
| Issue creation | `dispatch_groups.py` + `process-breakdown.yml` | Orchestrator calls `gh issue create` directly |
| Plan artifact | `.copilot-tasks/plan-{branch}.json` | `specs/{feature}/tasks.md` (SDD standard) |
| Base branch | `COPILOT_AGENT_BASE_REF` env var (GitHub-managed) | `git branch --show-current` or `$CLAUDE_BASE_REF` (GHA-injected) |
| Parallel execution | Multiple Copilot agents assigned simultaneously | Multiple GHA jobs, each invoking `claude` independently |
| Memory reads | `github` tool (cross-repo API call) | `Read` tool (local clone, `$CLAUDE_MEMORY_PATH`) |
| PR creation | Copilot opens PR automatically | Agent runs `gh pr create` explicitly |
| Failure handling | No built-in notification | GHA `continue-on-error` + comment + `agent:retry` label |

---

## 1. Frontmatter `tools` field

### Copilot tool names → Claude Code tool names

| Copilot | Claude Code | Notes |
|---|---|---|
| `read` | `Read` | Local filesystem only |
| `search` | `Grep`, `Glob` | `Grep` for content, `Glob` for file patterns |
| `edit` | `Edit`, `Write` | `Edit` for partial edits, `Write` for new files |
| `shell` | `Bash` | Same purpose |
| `agent` | `Agent` | Spawns sub-agents — orchestrator only |
| `github` | **removed** | Replaced by `Bash` + `gh` CLI throughout |
| `ado/*` | `mcp__ado__*` | ADO MCP unchanged — same calls, same params |

### New frontmatter format
```yaml
---
name: agent-name
description: One-line description of when to invoke this agent.
tools: [Read, Edit, Write, Bash, Glob, Grep]
---
```
Orchestrator only adds `Agent`. Remove `github` from all agents.

---

## 2. Trigger model — issue assignment → prompt injection

### Copilot
Agent was assigned to an issue. It read the issue via the `github` tool.

### Claude Code
The GitHub Actions workflow reads the issue and injects it into the `claude` invocation:
```bash
ISSUE_BODY=$(gh issue view $ISSUE_NUMBER --json body,title -q '"# " + .title + "\n\n" + .body')
claude -p "You are the {agent-name} agent.\n\n$ISSUE_BODY" --agent {name} --print
```

**In every agent:** remove all steps that say "read the issue you were assigned."
Replace with: *"The issue title and body are provided at the start of your context."*

---

## 3. `github` tool → `gh` CLI via `Bash`

| Action | Copilot (`github` tool) | Claude Code (`Bash` + `gh`) |
|---|---|---|
| Post comment on issue | `github` tool | `gh issue comment $ISSUE_NUMBER --body "..."` |
| Read another issue | `github` tool | `gh issue view $N --json body,title,labels` |
| Create issue | Not allowed (sandbox DNS blocked) | `gh issue create --title "..." --body "..." --label "..."` |
| Create PR | Automatic | `gh pr create --title "..." --body "..." --base "$CLAUDE_BASE_REF"` |
| Add label to issue | `github` tool | `gh issue edit $ISSUE_NUMBER --add-label "..."` |

For multi-line bodies always use a heredoc to avoid quoting issues:
```bash
gh issue comment $ISSUE_NUMBER --body "$(cat <<'EOF'
## Comment content here
Multi-line safe.
EOF
)"
```

**`ISSUE_NUMBER` and `CLAUDE_BASE_REF`** are always injected as env vars by the GHA workflow.

---

## 4. Memory Step 0 — standard block for every agent

Replace the old `github` tool cross-repo memory read with this standard block:

```markdown
## Step 0 — Load Memory

1. Read `$CLAUDE_MEMORY_PATH/index.md` using the `Read` tool.
   Skip this step entirely if the file does not exist.
2. Identify entries whose topics are relevant to your task (max 3).
3. Read those entry files: `$CLAUDE_MEMORY_PATH/entries/{ID}.md` using `Read`.
4. Read `.github/memory/index.md` for project-specific (PJ) entries — skip if absent.
5. Memory entries take precedence over the wiki. PJ entries override FE/ORG on the same topic.
```

`$CLAUDE_MEMORY_PATH` is set by the GHA workflow to the local clone path of `claude-agents/memory`.

---

## 5. Sub-agent invocation — orchestrator only

### Copilot
Copilot invoked sub-agents implicitly via instruction phrasing.

### Claude Code
Explicit `Agent` tool call. The orchestrator is the ONLY agent that spawns sub-agents.

```
Invoke the architect sub-agent:
Use the Agent tool with subagent_type "architect", passing:
- The full issue title and body
- The relevant memory entries loaded in Step 0

Wait for the result before continuing.
```

Both `architect` and `frontend-architect` are invoked sequentially (one after the other).
They return their output as text — no file writes, no git operations.

---

## 6. Plan artifact — JSON → `tasks.md`

### Copilot
Orchestrator wrote `.copilot-tasks/plan-{branch}.json` and git-pushed to trigger `process-breakdown.yml`.

### Claude Code
Orchestrator writes `specs/{feature}/tasks.md` directly and creates GitHub Issues itself.

**`tasks.md` format:**
```markdown
# Tasks — {feature name}

> Generated by orchestrator. Source of truth for all agent tasks.
> Spec: specs/{feature}/spec.md | Plan: specs/{feature}/plan.md

## Phase 1

| ID | Title | Agent | Depends on |
|---|---|---|---|
| login-spec-tests | [Frontend Test] Spec — Login | frontend-test | — |

## Phase 2

| ID | Title | Agent | Depends on |
|---|---|---|---|
| login-form-ui | [Frontend UI] LoginForm component | frontend-ui | login-spec-tests |
| login-data-layer | [Frontend Data] Auth hook + store | frontend-data | login-spec-tests |
```

**Issue creation replaces `dispatch_groups.py`:**
```bash
# Orchestrator creates issues directly — phase 1 active, phases 2+ blocked
gh issue create \
  --title "[Frontend Test] Spec — Login" \
  --body "See specs/{feature}/tasks.md for full context. Task ID: login-spec-tests" \
  --label "agent:frontend-test,phase:1,project:{slug}"
```

No JSON file. No `git push` trigger. No `process-breakdown.yml`.

---

## 7. Base branch — `COPILOT_AGENT_BASE_REF` → git context

### Copilot
`COPILOT_AGENT_BASE_REF` was set by GitHub when the issue was assigned with a base branch.

### Claude Code
The GHA workflow injects `CLAUDE_BASE_REF`:
```yaml
env:
  CLAUDE_BASE_REF: ${{ github.head_ref || github.ref_name || 'main' }}
```

In agent instructions: replace all `COPILOT_AGENT_BASE_REF` references with `CLAUDE_BASE_REF`.

For the orchestrator's base branch detection, simplify to:
```bash
BASE_REF="${CLAUDE_BASE_REF:-$(git branch --show-current)}"
```
Remove the entire Case A / Case B detection logic — it existed only because Copilot's sandbox
lacked reliable branch context.

---

## 8. PR creation — automatic → explicit

Every specialist agent must end with an explicit PR creation step:

```bash
gh pr create \
  --title "[Frontend UI] {feature}: component implementation" \
  --body "$(cat <<'EOF'
## Summary
Brief description of what was implemented.

Closes #$ISSUE_NUMBER

## Spec reference
specs/{feature}/spec.md
EOF
)" \
  --base "$CLAUDE_BASE_REF"
```

The `Closes #$ISSUE_NUMBER` line is mandatory — it drives the unblock cascade.

---

## 9. `unblock_issues.py` — keep phase logic, replace assignment

The script retains:
- Phase completion detection (are all phase N issues closed?)
- `blocked` label removal from phase N+1 issues
- Context comment injection before activation

The script removes:
- `replaceActorsForAssignable` GraphQL mutation (Copilot assignment)

Replaced with: the workflow invokes `claude` directly after unblocking:
```bash
# After removing blocked label, the workflow runs the agent
claude -p "$PROMPT" --agent $AGENT_NAME --print
```

---

## 10. Failure handling — add to every workflow

Every workflow that invokes `claude` must include:
```yaml
- name: Run agent
  id: agent_run
  run: claude -p "$PROMPT" --agent $AGENT_NAME --print > /tmp/output.txt 2>&1
  continue-on-error: true

- name: On failure — notify and label
  if: steps.agent_run.outcome == 'failure'
  run: |
    gh issue comment $ISSUE_NUMBER --body "$(cat <<EOF
    ## ⚠️ Agent failed: \`$AGENT_NAME\`
    **Run:** ${{ github.server_url }}/${{ github.repository }}/actions/runs/${{ github.run_id }}
    \`\`\`
    $(tail -30 /tmp/output.txt)
    \`\`\`
    Add label \`agent:retry\` to re-trigger when ready.
    EOF
    )"
    gh issue edit $ISSUE_NUMBER --add-label "agent:failed"
  env:
    GH_TOKEN: ${{ secrets.GITHUB_TOKEN }}
```

---

## 11. ADO MCP — no change

All `ado` MCP calls (`wiki_get_page_content`, `wiki_get_wiki_page`) are identical.
Ensure `ado` MCP is configured in the project's `.claude/settings.json`.

---

## Migration checklist per agent

- [ ] Update frontmatter `tools` (Copilot names → Claude Code names, remove `github`)
- [ ] Replace Step 0 with standard memory block using `Read` + `$CLAUDE_MEMORY_PATH`
- [ ] Remove "read the issue you were assigned" — context is injected via prompt
- [ ] Replace all `github` tool calls with `gh` CLI via `Bash`
- [ ] Replace `COPILOT_AGENT_BASE_REF` with `CLAUDE_BASE_REF`
- [ ] Add explicit `gh pr create` step (all specialist agents)
- [ ] Keep `ado` MCP calls unchanged
- [ ] Remove Copilot sandbox notes (DNS firewall, GraphQL mutations, sandbox limitations)
- [ ] Orchestrator only: replace sub-agent invocation with explicit `Agent` tool
- [ ] Orchestrator only: replace JSON plan + git push with `tasks.md` write + `gh issue create`
- [ ] Orchestrator only: simplify BASE_REF detection to single `$CLAUDE_BASE_REF` read
