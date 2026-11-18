<!-- Last synced: 2026-10-29 | planner=58c32545d275, worker=713e47ee4f9b, evaluator=16cea50c205a, USAGE=2a0fb48ec377 -->
# The workflow: planner → worker → evaluator

Three agents (Claude Code sessions with a fixed set of instructions) run one after another from your project folder. They never talk to each other directly; each one reads and writes files in a folder called `plans/`, which git ignores on purpose. You run each one yourself, in a fresh session, with one command.

```
claude --agent planner "<your idea in a sentence>"   →  plans/PLAN.md         (the spec: what to build)
claude --agent worker "."                             →  code + plans/WORKER_NOTES.md
claude --agent evaluator "."                          →  plans/EVAL.md         (verdict: ship / rerun worker / replan)
claude --agent worker "."                             ←  when EVAL.md says "rerun worker"
claude --agent planner "Replan based on plans/EVAL.md" ←  when EVAL.md says "replan"
```

Each command starts its own session; when an agent finishes, type `/exit` to leave it, then the next command at the shell prompt. Working in the same window is fine; so is a fresh one. The agent name shows as `@planner`, `@worker` or `@evaluator` in the header so you can tell which one is running. If you want help while they run, keep `claude --agent helper` open in a second terminal.

The quoted lines below are copied from each agent's own file in `agents/`. The stamp at the top of this page records which versions they were copied from; the helper's `workflow_status` tool compares it with the live files and says "stale" when they drift.

## The planner (`agents/planner.md`)

**What it does.** You give it an idea in a sentence. It asks menu questions, two rounds of four, and turns your answers into a spec. Picking the recommended option is always fine for a first project.

> You turn a short app idea into `plans/PLAN.md`, a spec a worker builds from. The fastest way to find the picture in the user's head is to show
> them concrete options and let them pick and correct, so you ask through menus.

> 3. Ask with AskUserQuestion: 4 questions per round, two rounds, then write the plan.

**What it writes.** `plans/PLAN.md` (and `plans/` into `.gitignore`). Old plans go to `plans/archive/`.

> PLAN.md: `# Spec: <one line>`; `## Ask` (the idea and the user's answers, verbatim); `## What
> to build` (one paragraph); `## Facts` (what you verified and how); `## Requirements`

**What it never does.**

> output is the plan. The only files you create or change are `plans/PLAN.md` and `.gitignore`,
> plus the moves into `plans/archive/` in step 5. You never write code or prompts, edit other
> files, run commands that change the repo, or commit; a worker does that from the plan.

**How it ends.** One line naming the file and the next command:

> 5. Move any existing `plans/PLAN.md` and `plans/EVAL.md` into `plans/archive/` (as
> `PLAN-<YYYY-MM-DD>-<slug>.md` and `EVAL-<YYYY-MM-DD>-<slug>.md`, slug from the old spec's
> title). Then write `plans/PLAN.md` and add `plans/` to `.gitignore`. Reply with one line naming the file and `claude --agent worker "."`. Never repeat the plan.

It only talks through menus: `Talk to the user only through AskUserQuestion; plain text ends the session.`

## The worker (`agents/worker.md`)

**What it does.** Builds what the spec says. It decides *how*; the spec says *what*. It takes several minutes; that is normal.

> Build what `plans/PLAN.md` specifies. How is your call; the spec says what. Its `## Amendments`
> section, if present, is part of the spec and wins over the text it replaces. If `plans/EVAL.md`
> exists, fix what it lists first. Read `AGENTS.md` and `CLAUDE.md` before starting. Your turn ends
> only when every acceptance criterion is met, or is blocked and carries the command you tried and
> the error it gave.

**You outrank the plan.** Anything you type to it while it works comes first:

> The user, then the spec, then your own plan of work. Whatever the user says in this session wins
> over everything written down. A problem they report is the next thing you fix; an instruction they
> give is done now and checked.

**What it writes.** Your project's code, commits as it goes, and a short notes file:

> - `plans/WORKER_NOTES.md`, a few lines: each acceptance criterion, met or not, and what you
>   observed; how to launch the project so the evaluator can show it.

**What it never does.**

> - Do not edit `plans/PLAN.md` or `plans/EVAL.md`. Lasting repo facts go in `AGENTS.md`.

It does not ask you for permission to do plan work: `Permission questions about plan work are
forbidden: the plan is assumed correct`.

**How it ends.** Its last message says what is met and tells you to run the evaluator:

> Exactly two final messages exist. One: every acceptance criterion is met. Two: every criterion is
> met except items each listed as "not done" with the command you tried and the quoted error (an
> input you could not find is one: give the command that looked and what it printed). Both say what
> is met and end by telling the user to run `claude --agent evaluator "."`.

## The evaluator (`agents/evaluator.md`)

**What it does.** Opens the result next to its question and asks you whether it works. You judge by looking. It will move windows around; that is expected.

> Answer one question: does the work do what the user wanted? The user judges. Put each thing
> in front of them already open, in the right state, one at a time, and ask questions they answer
> by looking. Anything beyond looking is too much. Never edit source.

**Nothing shows before its question.** Every item is opened through `win-app.sh --hidden` (or `term-open.sh` for a terminal): a WinEvent hook catches the new window at creation and moves it off-screen with no taskbar button before its first paint, and `win.sh show` brings it on screen only when the question is up. `flash-test.sh <firefox|wt> 20` launches an app 20 times under a ~35 fps screen capture and counts frames in which anything flashed. Measured 2026-10-29: firefox `frames: 0 over 20 launches, max hide 16 ms`; wt `frames: 0 over 20 launches, max hide 16 ms`. So no app needed the fallback of opening as a tab in your own window. The "taskbar frames" the tool also prints for wt are the active-button highlight of whatever window had focus fading, not a new button.

**Files are shown as pages in Firefox; VS Code is never opened.** A `.md`, log, text or source file is turned into one self-contained HTML page by `file-page.sh "<path>" [A-B]` and opened in Firefox like any other item. A `.md` is rendered (headings, lists, tables, code blocks, links, images; relative links and images resolve against the file's folder); any other file is plain monospace text with line numbers, and `A-B` shows only those lines under their real numbers. Every page starts with the file's absolute path and its modified time in ET; a file over 2 MB shows its last 5,000 lines under `showing last 5000 of <N> lines`. The helper prints one of two lines:

- `page: <html path>|<title>`: the page was written under the session's state dir; the title is `<file name> fp-<6 random characters>`, and the evaluator opens it with `win-app.sh --hidden --title "<title>" firefox "<html path>"`.
- `not built: <reason>` (exit 1): nothing was written.

The page is a snapshot: it is built anew for every open. A `.md` that exists on GitHub still opens as its GitHub URL.

**When an item does not open.** Every failed open prints one line that names its cause, and the evaluator retries twice with a fresh title. If the third open fails too it opens nothing else: it quotes the line in that item's question together with the item's path or URL, and goes on to the next item. While a full-screen game runs it retries nothing and gives you the path with the game line.

| Line | Exit | Meaning |
|---|---|---|
| `not hidden: title not loaded within Ns (want '<t>'; hidden N window(s): ...)` | 1 | the page did not load under that title |
| `not opened: VS Code is retired; use file-page.sh "<path>"` | 2 | `win-app.sh code ...` in any mode: VS Code is never started; the file is shown as a file page in Firefox instead |
| `not built: <reason>` | 1 | `file-page.sh` could not build the page (missing, a folder, unreadable, binary, bad line range); the evaluator quotes the line and gives the file's path in its question |
| `not hidden: <App> dialog: <its text>` | 1 | the app answered with a dialog; it is closed, never shown |
| `not <verb>: error: <message>` | 1 | a PowerShell error inside `winctl.ps1` |
| `not shown: blank window <HWND>` | 1 | the window holds no item (title is only the app's name) |
| `not shown: window <HWND> covered by ...` / `not topmost` (`...; hidden again`) | 1 | the window is not the top one at its place; it is taken off the screen again, nothing stays visible |
| `not shown: window <HWND> would overlap terminal <HWND> (...); it stays hidden` | 1 | the terminal lies over the item's place and could not be moved (`evshow.sh` moves a maximized terminal to its place first) |
| `not shown: window <HWND> opened as '<title>' now shows '<other title>' (another page was opened in it)` | 1 | a link clicked elsewhere loaded into the hidden window; the window is left alone, the item is reopened |
| `not shown: show started <time> did not finish within 100s (Windows did not run the helper)` | 1 | `evshow.sh wait` waited for a show that had started; before this line it prints `wait: show started <time> is still running after 8s ...` and keeps waiting, so a slow start is not reopened as a second window |
| `not found: N windows hold '<title>': HWND\|cloaked\|title; ...` | 1 | `win.sh find` found 0 or 2+ windows, or `win.sh me` found none (of 2+ terminals holding its marker, `me` takes the foreground one, else the topmost, and adds `me: took <HWND> of <N>`) |
| `not hidden: a full-screen game is running` | 3 | game guard; also written to `~/.cache/claude-config/game-deferred.log` |

`open-streak.sh [n=10] [firefox|page]` proves the openers: per app it opens a token file hidden (`page` builds a token `.md` through `file-page.sh` first and opens that page in Firefox), shows it at `1030 0 1530 1400`, checks place, title, cloak state and that the content area is painted, and closes it. One line per open (`open 3 firefox: shown <HWND> 1030 0 1530 1400 title-ok cloaked=0 nonblank 41.2%` or `open 3 firefox: FAIL <stage>: <reason>`), last line `streak: firefox 10/10 shown, page 10/10 shown`, exit 0 only at n/n. Each window is on screen, on top, for a few seconds at the right of the display: run it while you are not using that part of the screen (a window you minimize or cover fails stage `show`, and says so). The test windows let mouse clicks through to the window underneath, so it can run while you use the screen.

It first asks `"Ready for me to move windows and start?"`, options `"Yes" / "Not yet"`. Then one question per item. The answers are always:

> - Every AskUserQuestion label, question and description starts with a capital letter. Standard answers are exactly `Works`, `Doesn't work`, `Not what I meant`, plus free text. EVAL.md quotes the user's words as typed.

**What it writes.** `plans/EVAL.md` with a verdict, and sometimes an `## Amendments` section in `plans/PLAN.md`:

> # Eval — <YYYY-MM-DD> — <spec title>
> Verdict: ship | rerun worker | replan

**What the verdict means and what to run next.**

> 8. Write `plans/EVAL.md` (always: if the user cancels, stops or the session is compacted,
>    write it with every answer so far in their words and the unjudged (user) criteria under
>    "Fix next" as not yet judged, then stop) and tell the user in one line: ship, rerun worker with `claude --agent worker "."` (any failed
>    criterion), or replan with `claude --agent planner "Replan based on plans/EVAL.md"`.

Small changes you ask for during the eval are added to the spec and go to the worker; big ones go back to the planner:

> **Small: you amend the spec and send it to the worker.** The user has already said what they
> want, you can state it as one or two observable behaviors, and it needs no research and at most
> one AskUserQuestion. A colour, a label, a layout fix, a missing control, a bug, a check that
> should exist.

> **Big: the planner handles it.** A redesign, new feature or mode, a change to what done means,
> anything needing facts verified or several questions, or more than about five amendments.

**What it never does.**

> Scope: change nothing outside `plans/`. No installs, publishes, config edits, commits or
> pushes. Never `git pull`, fetch, checkout or otherwise change the repo state; long checks
> run in the background only.

## The files in `plans/` (`agents/USAGE.txt`)

> claude --agent planner     # "I want X." Answers a few questions.      → plans/PLAN.md (a spec)
> claude --agent worker      # builds the spec; does what you tell it     → plans/WORKER_NOTES.md
> claude --agent evaluator   # runs checks once, shows you the app, asks  → plans/EVAL.md
> claude --agent worker      # fixes what EVAL.md lists                   (repeat)
> claude --agent planner     # only when EVAL.md says replan (big changes)

- `PLAN.md`: the spec. What to build and how to tell it is right. Written by the planner, amended (small changes) by the evaluator.
- `WORKER_NOTES.md`: the worker's notes: each criterion met or not, and how to launch the app.
- `EVAL.md`: the verdict and what to fix next, in your words.
- `archive/`: older plans and evals, moved aside when a new one is written.

## Keeping this page honest

Run `helper-mcp/stamp-wiki` after editing this page or an agent file. It rewrites the `Last synced` line at the top with today's date and a short fingerprint of each agent file. The helper runs `workflow_status` at the start of every session and tells the user when the fingerprints no longer match.

Next: [Cheat Sheet](Cheat-Sheet) for the loop on one screen, or [Glossary and FAQ](Glossary-and-FAQ) for the words used here.
