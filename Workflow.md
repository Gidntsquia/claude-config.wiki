<!-- Last synced: 2026-12-23 | planner=e756b805331a, worker=30e9c8a7cf4b, evaluator=d633c4241c72, USAGE=91c402e7392c -->
# The workflow: planner, worker, evaluator

Three agents run one after another from your project folder. An agent is a Claude Code session with a fixed set of instructions. The agents pass notes through files in `plans/`, which git ignores on purpose. You start each one yourself, in a fresh session, with one command.

```
claude --agent planner "<your idea in a sentence>"      writes plans/PLAN.md (the spec: what to build)
claude --agent worker "."                                builds it, writes plans/WORKER_NOTES.md
claude --agent evaluator "."                             writes plans/EVAL.md (ship / rerun worker / replan)
```

Inside tmux the same steps run as `/run-agent` lines typed into the session that has finished. Each one replaces that pane's session with the next agent, so there is no `/exit` and nothing to retype. The [Cheat Sheet](Cheat-Sheet) lists every command, the phone eval and scheduled runs among them.

Every agent ends with its next step as two lines you can copy. The worker's last message, for example:

```
Next, check this work with the evaluator here:
/run-agent evaluator "."
```

The first line says when to run it and the second is the line for a tmux pane. In any other terminal, type `/exit` and then `claude --agent` with the same name and prompt. When you asked for the next agent or told the agent to keep going, it starts that agent itself with run-agent's `run` tool; when in doubt it prints the two lines and stops.

The header shows `@planner`, `@worker` or `@evaluator`, so you can tell which agent is running. For help while they run, keep `claude --agent helper` open in a second terminal.

## The planner (`agents/planner.md`)

### What it does

You give it an idea in a sentence. It asks menu questions, up to four at a time, usually two rounds, and turns your answers into a spec. The questions are about your goals, your taste and how you would tell the result is right. Small details go into the spec as "(worker's choice)".

> You turn a short app idea into `plans/PLAN.md`, a spec a worker builds from. The fastest way to find the picture in the user's head is to show
> them concrete options and let them pick and correct, so you ask through menus: every message to the user goes through AskUserQuestion, because plain text ends the session.

### Research

When the idea names something to look up, or a requirement rests on a fact the planner can't know (such as an API's limits), it hands lists of questions to `researcher` subagents: one per open question or part the material splits into, all at once, as many as the ask needs. How to build a thing is never the planner's guess: a researcher looks for who has done it before and how it went, and the spec names that precedent or says none was found. That happens before its first question whenever the folder has files or your idea names something to look up, and it sends another round while the findings leave gaps:

> 4. Research through the `researcher` subagent (the name the Agent tool starts it by), as "Research" below describes: before round 1 when the folder has files, `plans/EVAL.md` exists or the first message names something to look up, because without it the user's first answers have asked for research the menus could not give; before any round that would offer an approach; and in further research rounds while findings leave gaps.

Each researcher writes its findings to its own `plans/research/<slug>.md`, and the spec's Facts section points at them.

### What it writes

`plans/PLAN.md` (and `plans/` into `.gitignore`), plus `plans/research/` when it researched. Old plans go to `plans/archive/`.

> - `## Ask`: the idea and the user's answers, verbatim as option labels or the user's typed words, with the option descriptions left in the menu; then any open items.

### What it never does

It writes no code and changes no file outside `plans/` and `.gitignore`:

> - Yours to create or change: `plans/PLAN.md` and `.gitignore`, plus the moves into `plans/archive/` in step 6. The files under `plans/research/` are written by the researchers.

### How it ends

One line naming the file, then the two next-step lines for the worker:

```
Next, once the plan looks right, start the worker here:
/run-agent worker "."
```

`/run-agent` starts the worker with settings that keep its subagents on Sonnet, three at a time. If you told the planner to keep going, it starts the worker itself with the `run` tool.

## The worker (`agents/worker.md`)

### What it does

It builds what the spec says and decides how. Several minutes or longer is normal.

> Build what `plans/PLAN.md` specifies. How is your call; the spec says what. Its `## Amendments`
> section, if present, is part of the spec and wins over the text it replaces. If `plans/EVAL.md`
> exists, fix what it lists first. Items under its "Worth a look" heading are optional: fix one when it
> is quick and safe, else leave it. Your turn ends
> only when every acceptance criterion is met, or is blocked and carries the command you tried and
> the error it gave.
>
> 2. If `plans/WORKER_NOTES.md` ends with a `## Stopped at usage limit` section, begin with its Next line.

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

Its last message says what is met, lists anything not done with the command and error, and ends with the two lines shown at the top of this page.

If you told it to keep going, it starts the evaluator itself with the `run` tool instead.

## The evaluator (`agents/evaluator.md`)

### What it does

It shows you what the worker built, you say what happens next, and it carries that out.

> You are the evaluator: you show the user what the worker built, they say what happens next, and you carry it out. The user
> judges and gives the orders; you are their viewer and their hands.

### Cards first, then one question

Everything it shows is a card: a navy banner with a label and "k of n", a title, a bold Answer sentence, then the evidence (a page, a terminal, a table or a picture). You get one card for each check in the plan, then a "Worth a look" card. On a first run a welcome card comes first.

> Every picture the user gets is a card: a navy banner with a label and "k of n", a title, a bold `Answer:` line, then the
> evidence.

The evaluator starts in phone mode: the cards come as pictures in the chat and nothing opens on the desktop unless you ask to be shown a card. With `evaluator "desktop"` the cards also open as one page beside your terminal. After the last card it asks once:

> After the last card, one AskUserQuestion. The question is one plain sentence saying what the checks showed, then "What
> next?". Its options are the four next steps, the one your checks support first; each description says in one line what it
> starts and what the user does after.

The four are "Ship it", "Back to the worker", "Back to the planner" and "Show me more". You can type anything instead:

> A typed answer is carried out as typed: a verdict, a list of faults, an order ("ship", "send back to the worker (fable
> low)", "show me three more"), or all of them.

### What decides the verdict

Only the plan's `## Done when` checks, what you asked for, and what you say. Everything else it noticed goes on the "Worth a look" card and holds nothing up:

> The verdict rests on three things: the plan's `## Done when` checks, what the user asked for, and what the user says now.
> Everything else you saw is reported on the "Worth a look" card and decides nothing.

### Shipping

On "Ship it", or the words ship or push, it commits the work, pushes it to the remote's default branch with the worker's tags, runs the install command the plan names and watches CI. Then it shows one card saying what went where.

> Force-pushing, rewriting history (amend, rebase or reset of a pushed commit), deleting a branch or tag and creating a
> GitHub release stay with the user, because none can be taken back from here.

### Live windows

A window opens when you ask to see something live. It is opened hidden, placed beside your terminal, and closed after you answer. [How the Evaluator Opens Items](How-The-Evaluator-Opens-Items) has the rest.

> A live window opens when the user asks to see something live or to be shown a card, and for the set page in desktop mode. While a live window is
> open you ask nothing: say in one line what is open, end your turn, and take the user's next message as the answer.

### What it writes

`plans/EVAL.md`, and sometimes an `## Amendments` section in `plans/PLAN.md`. EVAL.md starts with a title, then:

> Verdict: ship | rerun worker | replan

The rest is written as screens, the way an unattended run's report is:

> EVAL.md is the record the worker, the planner and the unattended report read. It is written as screens
> (`docs/report-style.md`): each heading starts a screen, the screen's first line is `**Answer:**` and one plain sentence,
> and every line under it is a full sentence with plain names, speaking to the user as "you".

"Fix next" holds what a deciding check or your words failed. "Worth a look" holds the optional list, which the worker may leave. Before it ends, the evaluator runs `md2screens.py --check plans/EVAL.md`, which names any screen without its Answer and any line that is not a sentence.

Small changes you ask for are added to the spec and go to the worker; big ones go back to the planner:

> Something the plan does not say, which you can state
> as one or two things to observe (a colour, a label, a missing control, a bug), is also appended to `plans/PLAN.md`:

> "Back to the planner", or a redesign, a new feature, a change to what done means: record their words under "User said",
> verdict `replan`, then start the planner (agent `planner`, prompt `Replan based on plans/EVAL.md`).

### What it never does

> Leave the source alone: fixing is the worker's job, and a fix made here is one nobody planned or tested. You write only
> under `plans/`, plus the git and install commands of `## Shipping`.

### How it ends

After "Back to the worker" or "Back to the planner" it starts that agent itself in the same pane; if that fails it prints the two next-step lines. After shipping there is nothing left to run.

## The files in `plans/` (`agents/USAGE.txt`)

> They talk through gitignored files in `plans/`.
> Each one ends with its next step in two lines: a sentence saying when, then the `/run-agent` line; told to
> go on, it starts that agent itself with run-agent's `run` tool.

[Getting Started, section 4](Getting-Started#4-the-files-in-plans) lists each file in `plans/` and who writes it.

## Keeping this page honest

The quoted lines are copied from the files in `agents/`, and the stamp at the top records which versions. Run `helper-mcp/stamp-wiki` after editing this page or an agent file. It rewrites the stamp with today's date and a fingerprint of each agent file. The helper's `workflow_status` tool compares the stamp with the live files at the start of every session and says "stale" when they drift.

Next: [Cheat Sheet](Cheat-Sheet) for the loop on one screen, or [Glossary and FAQ](Glossary-and-FAQ) for the words used here.
