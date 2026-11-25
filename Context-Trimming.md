# Context Trimming

On 2026-10-08 I turned off the Workflow tool to save context. `settings.json` has `"permissions": {"deny": ["Workflow"]}` and `"enableWorkflows": false`, so the tool's definition never loads. To bring it back, remove both.

The same night I also made these changes:

- I set `"env": {"ENABLE_CLAUDEAI_MCP_SERVERS": "false"}` so claude.ai connectors (Claude Docs) don't load into Claude Code. Remove it to get them back.
- I added `SendFeedback`, `ScheduleWakeup`, and `ReportFindings` to `permissions.deny` (about 2k tokens). ScheduleWakeup only works with `/loop` and ReportFindings only with `code-review`, both of which are off. Remove them from the list to get them back.
- I set `"workflowKeywordTriggerEnabled": false`.
- I added `skillOverrides`, which also works on built-in skills. The next section lists its values.
- I removed the `CLAUDE.md` rule "Re-read a file immediately before Edit if a previous Edit failed on string match." The Edit tool already reports a mismatch, so the rule cost tokens without changing behavior.
- I shortened the descriptions in my auto-memory index (`~/.claude/projects/*/memory/MEMORY.md`, outside this repo) to about 8 words each, since the full detail is in each memory file. `CLAUDE.local.md` stays a separate file because it holds per-machine notes and is gitignored.
- I emptied the ai-sandbox auto-memory, which loaded in every session there. I deleted two stale memories (orchestration reports, the second-device week). I moved the agent memories into agent-eval-experiment's project memory and the config memories into this repo's project memory. `CLAUDE.md` now has a one-line pointer to this repo.

## skillOverrides

Each skill takes one of four values:

- `"on"` (the default): listed with its description.
- `"name-only"`: listed by name only, a few tokens each. Claude or I (`/name`) can still invoke it. I use this for skills I call a few times a month, where the name says what the skill does.
- `"user-invocable-only"`: hidden from Claude, but `/name` still works. I use this for my own skills and for `schedule`, `init`, `simplify`, and `security-review`.
- `"off"`: hidden from both. I use this for everything else I don't use, such as `loop`, `code-review`, the browser and computer-use skills, and `deep-research`.

This cut the skill listing from 17 full entries to 6 (about 2.6k tokens down to 1.2k). Change a skill in `/skills` or in `settings.json`. The overrides used to live in ai-sandbox's `.claude/settings.local.json`. I moved them here so they apply everywhere.

## The v1.3.0 trims

v1.3.0 ships these for everyone who installs with `--settings replace` or `merge`. Each row gives the line in `settings.json` that brings the item back. After a change, restart Claude Code.

| Trimmed | Setting now | To turn it back on |
|---|---|---|
| `update-config`, `claude-api`, `run`, `claude-approvals` skills | `"<name>": "name-only"` in `skillOverrides` | delete the line, or set it to `"on"` |
| `ship-local`, `steward` skills | `"<name>": "user-invocable-only"` in `skillOverrides` | delete the line, or set it to `"on"` |
| `docx`, `pdf`, `pptx`, `xlsx` skills | `"anthropic-skills:<name>": "off"` in `skillOverrides` | set it to `"name-only"` or `"on"` |
| frontend-design plugin | `"frontend-design@claude-plugins-official": false` in `enabledPlugins` | set it to `true` |
| easel server | `{"serverName": "easel"}` in `deniedMcpServers` | delete that entry |
| Claude in Chrome server | `{"serverName": "claude-in-chrome"}` in `deniedMcpServers` | delete that entry |

With `"name-only"` the skill still works when Claude or you call it by name. With `"user-invocable-only"` only `/name` typed by you starts it. With `"off"` neither does.

If you installed with `--settings merge`, your own value for any of these lines wins over the repo's, so a skill you turned on stays on.

## Restore point

The git tag `pre-trim-2026-10-08` marks the config before any of this trimming. If something breaks, run `git checkout pre-trim-2026-10-08 -- settings.json` (or the whole tree) and restart Claude Code.

## Agent and Artifact

I also wanted Agent and Artifact to load only when needed, and Claude Code has no setting for that. On-demand loading (ToolSearch) only covers MCP tools and the built-ins Claude Code picks itself. Since v1.3.0 the `defer-artifact` mod does it for Artifact ([Features](Features) says how to turn it off). Agent still loads in every session. Revisit if a setting appears.

Back to [Home](Home).
