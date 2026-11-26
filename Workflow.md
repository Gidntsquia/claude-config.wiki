<!-- Last synced: 2026-11-26 | planner=f151b403341e, worker=d4497544e3ec, evaluator=8a2ad07c1c83, USAGE=0af1839bb98c -->
# The workflow: planner, worker, evaluator

Three agents run one after another from your project folder. An agent is a Claude Code session with a fixed set of instructions. The agents pass notes through files in `plans/`, which git ignores on purpose. You start each one yourself, in a fresh session, with one command.

```
claude --agent planner "<your idea in a sentence>"      writes plans/PLAN.md (the spec: what to build)
claude --agent worker "."                                builds it, writes plans/WORKER_NOTES.md
claude --agent evaluator "."                             writes plans/EVAL.md (ship / rerun worker / replan)
```

Inside tmux the same steps run as `/run-agent` lines typed into the session that has finished. Each one replaces that pane's session with the next agent, so there is no `/exit` and nothing to retype. The [Cheat Sheet](Cheat-Sheet) lists every command, the phone eval and scheduled runs among them.

Every agent ends with its next step as three lines you can copy. The worker's last message, for example:

```
Next, check this work with the evaluator here:
/run-agent evaluator "."
Without run-agent: claude --agent evaluator "."
```

The second line is for a tmux pane and the third for any other terminal.

The header shows `@planner`, `@worker` or `@evaluator`, so you can tell which agent is running. For help while they run, keep `claude --agent helper` open in a second terminal.

## The planner (`agents/planner.md`)

### What it does

You give it an idea in a sentence. It asks menu questions, four at a time, usually two rounds, and turns your answers into a spec.

> You turn a short app idea into `plans/PLAN.md`, a spec a worker builds from. The fastest way to find the picture in the user's head is to show
> them concrete options and let them pick and correct, so you ask through menus.

### Research

When a requirement rests on a fact the planner can't know, such as an API's limits, it hands the question to `researcher` subagents, at most three at once:

> 4. Research, once, through the `researcher` subagent (Agent tool); you never look facts up
>    yourself beyond step 1's read.

Each finding longer than a line goes under its own heading in `plans/research/<slug>.md`, and the spec's Facts section points at it.

### What it writes

`plans/PLAN.md` (and `plans/` into `.gitignore`), plus `plans/research/` when it researched. Old plans go to `plans/archive/`.

> PLAN.md: `# Spec: <one line>`; `## Ask` (the idea and the user's answers, verbatim as option labels or the user's typed words,

### What it never does

It writes no code and changes no file outside `plans/` and `.gitignore`:

> output is the plan. The only files you create or change are `plans/PLAN.md`, files under `plans/research/` and `.gitignore`,

### How it ends

One line naming the file, then the three next-step lines for the worker:

```
Next, once the plan looks right, start the worker here:
/run-agent worker "."
Without run-agent: CLAUDE_CODE_SUBAGENT_MODEL=sonnet CLAUDE_CODE_MAX_CONCURRENT_SUBAGENTS=3 CLAUDE_CODE_MAX_SUBAGENT_SPAWN_DEPTH=1 claude --agent worker "."
```

The settings before `claude` keep the worker's subagents on Sonnet, three at a time. `/run-agent` adds them for you.

## The worker (`agents/worker.md`)

### What it does

It builds what the spec says and decides how. Several minutes or longer is normal.

> Build what `plans/PLAN.md` specifies. How is your call; the spec says what. Its `## Amendments`
> section, if present, is part of the spec and wins over the text it replaces. If `plans/EVAL.md`
> exists, fix what it lists first. Read `AGENTS.md` and `CLAUDE.md` before starting. Start: if
> `plans/WORKER_NOTES.md` ends with a `## Stopped at usage limit` section, read it first and begin with
> its Next line (the section stays in the file as history).

### You outrank the plan

Anything you type to it while it works comes first:

> The user, then the spec, then your own plan of work. Whatever the user says in this session wins
> over everything written down. A problem they report is the next thing you fix; an instruction they
> give is done now and checked.

### What it writes

Your project's code, commits as it goes, and a short notes file:

> - `plans/WORKER_NOTES.md`, a few lines: each acceptance criterion, met or not, and what you
>   observed; how to launch the project so the evaluator can show it.

### Blocked, waiting or out of usage

A step counts as blocked only with the command the worker ran and the error it got. [When the Worker Is Blocked or Waiting](When-The-Worker-Is-Blocked-Or-Waiting) covers refused commands, usage-guard, long waits and the usage limit.

### What it never does

> - Do not edit `plans/PLAN.md` or `plans/EVAL.md`. Lasting repo facts go in `AGENTS.md`.

It does not ask permission for plan work, and its last message never ends on a question or an offer.

### How it ends

Its last message says what is met, lists anything not done with the command and error, and ends with the three lines shown at the top of this page.

## The evaluator (`agents/evaluator.md`)

### What it does

It opens the result next to its question and asks whether it works. It moves windows around, which is expected.

> Answer one question: does the work do what the user wanted? The user judges. Put each thing in front of them already open, in the
> right state, one at a time, and ask questions they answer by looking. Anything beyond looking is too much. Never edit source.

### Hidden opens, then one question per item

On the desktop the evaluator opens every item before it asks anything, each one hidden off-screen. Then it asks once:

> Then ask one AskUserQuestion: "Ready for me to move windows and start?",
>    options "Yes" / "Not yet" (on "Not yet" the watcher keeps waiting).

After you answer, each item is shown with one question, and the next item comes only after you answer. With `evaluator "phone"` nothing opens on the desktop, and each item comes as a picture in the chat.

Files are shown as pages in Firefox (on a Mac, as text inside your terminal), and VS Code is never opened. [How the Evaluator Opens Items](How-The-Evaluator-Opens-Items) has the rest.

### What it records about the opens

`plans/EVAL.md` quotes three lines per item and one for the whole eval:

> EVAL.md quotes, for EVERY item, its `hidden:`
>    line, its `elapsed N s (answer -> shown)` line and its `question emitted ... (shown -> question N s)` line verbatim, next to its
>    criterion, and the `no-flash: ...` line once, as printed, on the line after the verdict.

The other page explains each line. You answer `Works`, `Doesn't work`, `Not what I meant` or your own words, and EVAL.md quotes them as typed.

### What it writes

`plans/EVAL.md`, and sometimes an `## Amendments` section in `plans/PLAN.md`. EVAL.md starts with a title, then:

> Verdict: ship | rerun worker | replan

Small changes go into the spec for the worker. Big ones go back to the planner:

> **Small (sort first; if unsure, ask the user which): you amend the spec and send it to the worker.** The user has said what they
> want, you can state it as one or two observable behaviors, and it needs no research and at most one AskUserQuestion (a colour, a
> label, a layout fix, a missing control, a bug, a check that should exist).

> **Big: the planner handles it.** A redesign, new feature or mode, a change to what done means,
> anything needing facts verified or several questions, or more than about five amendments.

### What it never does

> Scope: change nothing outside `plans/`: no installs, publishes, config edits, commits, pushes, `git pull`, fetch, checkout or other
> change to the repo state (if the user asks for one, record it as an amendment or "User said"); long checks run in the background.

### How it ends

One line with the verdict, then the three next-step lines. For "rerun worker" they are the worker lines the planner ends with. For "replan" they start the planner with `"Replan based on plans/EVAL.md"`. For "ship" there is nothing left to run.

## The files in `plans/` (`agents/USAGE.txt`)

> They talk through gitignored files in `plans/`.
> Each one ends with its next step in three lines: a sentence saying when, the `/run-agent` line, and the
> plain `claude --agent` line.

[Getting Started, section 4](Getting-Started#4-the-files-in-plans) lists each file in `plans/` and who writes it.

## Keeping this page honest

The quoted lines are copied from the files in `agents/`, and the stamp at the top records which versions. Run `helper-mcp/stamp-wiki` after editing this page or an agent file. It rewrites the stamp with today's date and a fingerprint of each agent file. The helper's `workflow_status` tool compares the stamp with the live files at the start of every session and says "stale" when they drift.

Next: [Cheat Sheet](Cheat-Sheet) for the loop on one screen, or [Glossary and FAQ](Glossary-and-FAQ) for the words used here.
