# Features

Everything this repo installs, in more detail than the README. The [Workflow](Workflow) page covers the planner, worker and evaluator in their own words.

## The agents

Run each one from a project root:

```
claude --agent planner            # Turns what you ask for into plans/PLAN.md
claude --agent worker             # Builds what PLAN.md specifies
claude --agent evaluator "."        # Shows the result as cards (pictures in the chat, no windows: phone mode, the default), asks what happens next, ships on your word
claude --agent evaluator "desktop"  # Same at the desk: the cards also open as one page beside your terminal
claude --agent helper             # Guides a beginner through the planner, worker and evaluator
claude --agent assistant          # Runs your tmux sessions from one chat
claude --agent report-writer      # Writes the essay a study's data supports
claude --agent report-checker     # Second set of eyes on a report
```

- The planner asks a few questions and writes a spec with the requirements and acceptance criteria. It doesn't decide how to build anything. When a requirement rests on a fact it can't know, or the plan needs an approach, `researcher` subagents look it up, find who has done it before, and write what they find in `plans/research/`.
- The worker builds the spec and follows what you tell it over what the plan says. It never ends a session on a question. When only time is left (a long run, a scrape) it schedules its own relaunch. At the usage limit it writes what's done and what's next and hands off to a fresh worker.
- The evaluator shows what was built as cards, each with a banner, a title, an Answer sentence and the evidence, then asks one question: ship it, back to the worker, back to the planner, or show more. Whatever you type is the verdict. On "ship" it commits and pushes in that session. Small changes you ask for are added to the spec, and big ones are sent back to the planner. It never edits code. By default (phone mode) the cards come as pictures in the chat and nothing opens. Started as `evaluator "desktop"` it also opens one page of the cards beside your terminal, hidden until it is in place, so no window flashes up while you work.
- Every agent ends with its next step in two lines: when to run it, and the `/run-agent` line.
- The helper asks where you are in the workflow, then helps one step at a time. It answers only from the agent files, the wiki and the Claude Code docs, through a small MCP server in `helper-mcp/`.
- The report-writer writes its essay in a storyteller's voice. Your ask is quoted first, then come one moment of the study as a scene, the "But" and the answer. Every figure is a sourced `{key}`. A report-checker subagent reads the essay once in the background, and the writer runs it itself. Both run on Opus at medium effort. `skills/write-report/SKILL.md` says when and how to call the writer.

## run-agent

`/run-agent <agent>` swaps a tmux pane's Claude session for the chosen agent, for example `/run-agent worker` after the planner finishes.

- It replaces the pane, schedules the run or opens the window at once. Add `confirm` to be asked first.
- Loose phone typing works: `worker fable low effort`, `model=opus`, and typos get corrected.
- A time schedules the run: `at 9pm`, `in 2h`, or `after window` to start when the 5-hour usage window resets. `until 7am` caps the wait.
- Add `window` (or `split`) to open the agent in a new tmux window.
- Join runs with `+` to start several side by side in one new window. Four planners make a 2x2 grid.
- `/run-agent jobs` lists what is scheduled, `/run-agent cancel` drops it, and `run-agent clean` deletes old job files.
- If a reboot or WSL restart stops a scheduled run, it is picked up again when WSL starts. A run that came due while it was down is skipped.

## The assistant

The assistant runs your tmux sessions from one chat. It reports where each project is, starts an agent in a free pane, answers a waiting session, closes or retiles panes, and schedules runs.

Its agent file, MCP server (seven tools) and guard hook all live in `assistant/` (`assistant.md`, `mcp/server.py` with its modules beside it, `hooks/guard.py`). They are outside `agents/`, so the assistant is not installed for every folder. It starts only in a project whose `.claude/agents/assistant.md` is a link to `assistant/assistant.md`:

```
ln -s <clone>/assistant/assistant.md <project>/.claude/agents/assistant.md
```

The guard hook stops it from closing your own panes or answering an evaluator's questions for you.

## usage-guard

usage-guard (`hooks/usage-guard/`, Claude Code 2.1.296+) counts a worker's expensive launches. It stops more than 2 headless `claude` runs or 3 subagents at once. A launch past 30 a day per project, or past the worker's launch plan, is refused with the `guard allow` line you can run. A refusal ends that one call and the worker goes on with the rest. The worker sees its count, and `guard status`, `guard allow 2h` and `guard usage` let you check or lift it.

## Skills

- `/code-cleanup` plans a cleanup of a project's code. You type it in `claude --agent planner`, it has the code read for the faults AI agents leave, asks one round of questions and writes the plan for the worker.
- `/restore-sessions` reopens the Claude Code sessions a Windows Update restart or WSL stop killed, each in its own tmux pane.
- `review-skill` audits a SKILL.md for correctness, edge cases, and token use.
- `test-speedup` sets up parallel runs and fast/slow tiers for a slow test suite.
- `weekly-roundup` builds an artifact of what I worked on in the past week from git activity.
- `write-readme` writes a README like this repo's and moves the detail into the wiki.

## The defer-artifact mod

The `defer-artifact` mod (`mods/defer-artifact/`, Claude Code 2.1.293+) keeps the Artifact tool's schema out of every session, about 9.6k tokens per request. Claude loads it through ToolSearch when you ask for an artifact. install.sh turns it on through `CLAUDE_CODE_PLUGIN_DIRS`. To turn it off, disable it in `/plugin` or remove that entry.

## Status line and terminal

- `statusline.sh` draws the status line in the gruvbox colors from my starship prompt, with a different color for each model. `./install.sh --statusline plane` swaps in a plane mascot with easter eggs, and `bash ~/.claude/statusline.sh --preview plane` shows every one.
- With `--terminal`, new terminal tabs open tmux with 4 panes in your projects folder and the starship prompt. On WSL that is the Windows Terminal profile for your distro, in JetBrainsMono Nerd Font, with Windows Terminal kept at 18% volume after reboots. On macOS it is an iTerm2 "Claude tmux" profile.
- `--default-profile` also makes it the profile new windows open with.
- The install links the evaluator's tools into `~/.claude/local-tools/`: `local-tools/common/` on every computer, plus `local-tools/wsl/` on WSL or `local-tools/macos/` on a Mac. They are the scripts the evaluator uses to open, place and close the windows it shows you. On a Mac they show each item as a page in a separate Firefox that they close again, and never touch your terminal; phone pictures come from the same Firefox, headless.

## Install notes

- The installer makes no backup copies.
- If you already have an agent or skill with one of this repo's names, yours stays and the repo's is not installed. `--agent-clash keep|replace|skip` changes that.
- `~/.claude/skills/synced` is managed by Claude and stays out of the repo.
- Never add `.credentials.json`, `history.jsonl`, `projects/`, or any other session data to the repo.

Back to [Home](Home).
