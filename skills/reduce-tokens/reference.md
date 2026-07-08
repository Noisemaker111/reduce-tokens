# reduce-tokens — reference

## Load-bearing keep-list — NEVER cut

Removing any of these breaks the harness or a core workflow. They are not candidates regardless of usage counts:

- **Shells:** `Bash`, `PowerShell`
- **File ops:** `Read`, `Edit`, `Write`, `Glob`, `Grep`
- **Core:** `Skill`, `Agent`
- **Background workers:** `TaskCreate`, `TaskGet`, `TaskList`, `TaskOutput`, `TaskStop`, `TaskUpdate` — keep if the user runs background agents / fanout
- **Worktree flow (repos that require it):** `EnterWorktree`, `ExitWorktree`
- **Continue a spawned agent:** `SendMessage` — keep if the user uses the Agent-fanout pattern

## Removable catalog — cut when usage scan shows zero

Grouped by how to remove them. Sizes are rough (a full Sonnet payload); yours will differ.

### Big single tools (bare-name deny, or a flag)
| tool | ~tok | remove via | notes |
|---|--:|---|---|
| `Workflow` | ~5,300 | `enableWorkflows: false` | keep only if the user authors Workflow() scripts; Agent-tool fanout does not need it |
| `DesignSync` | ~2,200 | deny | Figma-style design sync |
| `Monitor` | ~1,900 | deny | polls external state; bg agents notify without it |
| `Artifact` | ~1,400 | deny or `disableArtifact: true` | publishes web pages |
| `AskUserQuestion` | ~1,200 | deny | in-tool multiple-choice; **ask confirmations in text before denying this** |
| `ScheduleWakeup` | ~1,000 | deny | `/loop` dynamic pacing |
| `ReportFindings` | ~500 | deny | **functional:** backs `/code-review` structured output — keep if they review |
| `NotebookEdit` | ~400 | deny | Jupyter |
| `PushNotification`, `RemoteTrigger` | ~750 | deny | remote/notify |

### Plan mode (confirm first)
`EnterPlanMode`, `ExitPlanMode` (~1,700 together) — deny only if the user never uses plan mode.

### Cron / scheduling (deny if no scheduled cloud tasks)
`CronCreate`, `CronDelete`, `CronList`.

### MCP connectors — the biggest cluster
If the user "doesn't use MCPs," one flag clears the claude.ai-provided servers:
- `disableClaudeAiConnectors: true` → drops `claude-in-chrome` (~22 tools, ~6.4k tok), `computer-use`, `Claude_Preview` (preview_* browser-verify — **functional**, confirm), `visualize` (show_widget), `mcp-registry`, `scheduled-tasks`.

Desktop-app integration may not be a "connector" — deny these by bare name if they persist:
`mcp__ccd_session__*` (task chips, chapter markers — cosmetic), `mcp__ccd_session_mgmt__*` (session search/archive), `mcp__ccd_directory__request_directory`.

User-registered MCP servers (`.mcp.json` / `claude mcp add`) are removed differently — `disabledMcpjsonServers: ["name"]` or `claude mcp remove`, not deny rules.

### Skills
- `disableBundledSkills: true` — removes the **entire** Anthropic catalog from the payload in one flag (docx, pdf, pptx, xlsx, schedule, setup-cowork, consolidate-memory, skill-creator, dataviz, artifact-design, review, init, …). Their **slash commands stay typable.** All-or-nothing.
- Keep a few bundled ones? Skip the flag and use `skillOverrides` per skill instead.
- Non-bundled / plugin skills (no `anthropic-skills:` prefix) aren't touched by the flag — cut individually: `skillOverrides: { "<name>": "off" }`.
- **`"off"`** = removed from payload and not invocable. **`"user-invocable-only"`** = not proactively loaded, but still typable as `/<name>`. Prefer `user-invocable-only` when the user might still want to type it.
- Keep skills with genuine **auto-trigger** value in the user's actual work (repo-specific skills, debugging, design, research they use).

## Settings mechanics

- **Bare name vs scoped rule:** `"NotebookEdit"` (bare) removes the tool definition from the payload. `"Bash(rm *)"` / `"Skill(dataviz)"` (scoped) blocks the matching call but **leaves the schema in the payload** — no token savings. To shrink, always use bare names.
- **Merge, don't overwrite:** load the existing file, add `permissions.deny` entries and flags, preserve `hooks`/`model`/everything else. Validate it still parses.
- **Global vs project:** `~/.claude/settings.json` applies everywhere; `<repo>/.claude/settings.json` is per-project. Editing the global file needs no worktree; editing a repo's `.claude/settings.json` follows that repo's worktree rules.
- **Takes effect on restart** — settings are read at startup, not live.

## Example applied block

```json
{
  "enableWorkflows": false,
  "disableClaudeAiConnectors": true,
  "disableBundledSkills": true,
  "skillOverrides": {
    "computer-use": "off",
    "orchestration": "off"
  },
  "permissions": {
    "deny": [
      "DesignSync", "Monitor", "Artifact", "AskUserQuestion",
      "ScheduleWakeup", "NotebookEdit", "PushNotification", "RemoteTrigger",
      "CronCreate", "CronDelete", "CronList",
      "EnterPlanMode", "ExitPlanMode",
      "mcp__ccd_session__spawn_task", "mcp__ccd_session__mark_chapter"
    ]
  }
}
```

## Usage-scan command (Step 2)

```bash
# tally every tool/MCP invoked across this project's sessions
dir=~/.claude/projects/$(pwd | sed 's#[/:.]#-#g; s#^-##')
grep -hoE '"name":"[A-Za-z0-9_]+"' "$dir"/*.jsonl 2>/dev/null | sort | uniq -c | sort -rn
```
Anything in the removable catalog that does **not** appear here is a cut candidate. Cross-check against the current conversation too.
