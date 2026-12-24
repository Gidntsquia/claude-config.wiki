# Getting Started

This page starts with a terminal open in a folder and Claude Code installed. If you don't have that yet, do [Setting Up Claude Code](Setting-Up-Claude-Code) first.

From there it takes you to your first finished app, using three agents that take turns. The planner writes down what to build. The worker builds it. The evaluator shows it to you and asks whether it works. A fourth agent, the helper, answers questions. Start it with `claude --agent helper` whenever you are unsure.

The [Glossary and FAQ](Glossary-and-FAQ) explains words like spec and acceptance criteria.

## 1. Make a folder for the app

Each project lives in its own folder. The agents read and write files there and nowhere else. This page uses `~/my-first-app`, the same folder as the setup page (`mkdir -p` does nothing if it already exists). Type each line and press Enter after it:

```
mkdir -p ~/my-first-app
cd ~/my-first-app
```

The first time an agent starts in a new folder, Claude Code asks whether you trust it. Pick "Yes, I trust this folder". There is a picture in [Setting Up Claude Code, section 4](Setting-Up-Claude-Code#4-first-run).

If you see `No such file or directory`, the `mkdir -p` line did not run. Paste both lines again, one at a time, and press Enter after each.

## 2. Run the loop

You run three commands, one after the other, each from inside the project folder. Each one starts its own Claude Code session. When an agent says it is finished, type `/exit` to leave it, then type the next command.

### The planner asks you questions

```
claude --agent planner "."
```

The `"."` means "no idea yet, ask me". The planner's first question is then "What should this first app do?", with a few app ideas to pick from. Once you have your own idea, put it in the quotes: `claude --agent planner "A tip calculator"`.

The planner asks a few menu questions. Each option is a suggestion, and the one marked "(Recommended)" is a safe pick. Press the option's number to choose it, and press Enter to move on. The tabs above the question show how many questions are left. This page picks the recommended "1. Personal to-do / task tracker":

![The planner's first menu question, What should this first app do?, with 1. Personal to-do / task tracker (Recommended) selected](images/13-planner-first-menu.png)

If you see a permission prompt about reading or listing files, press Enter for Yes. The planner only reads your folder. If you see `Agent "planner" not found`, the config repo is not installed. Go back to [Install This Config Repo](Install-This-Config-Repo).

It finishes after two rounds of four questions. By then it has written `plans/PLAN.md`, the spec, which lists what the app must do (its acceptance criteria). It ends by naming the file and the next command, `claude --agent worker "."`.

![The planner's closing line: Wrote plans/PLAN.md; build it with claude --agent worker "."](images/14-planner-done.png)

If you see another question, answer it. The planner asks up to eight. If it stops with an error, type `/exit` and run the same planner command again. It continues from what it has.

### The worker builds it

```
claude --agent worker "."
```

Type `/exit` to leave the planner first, then run this. The worker reads the spec and builds the app. While it works you see what it is doing and a spinner with the elapsed time. Several minutes is normal.

![The worker running: the command it is running and the spinner](images/15-worker-running.png)

If you see a permission prompt, read the command. If it is inside your project folder, press Enter for Yes.

If the screen is still for more than ten minutes with no spinner, press Enter once. If nothing changes, type `/exit` and run the worker command again.

It ends by listing what it checked and what it did not, and then names the next command, `claude --agent evaluator "."`.

![The worker finishing: each criterion listed and the evaluator command named](images/16-worker-done.png)

If the worker is still asking you something, answer it. What you type wins. If it ends with items marked "not done", that is fine. The evaluator will list them in `plans/EVAL.md` for the next worker run.

### The evaluator shows you the app

```
claude --agent evaluator "."
```

Type `/exit` to leave the worker first, then run this. The evaluator checks the work, then shows you a set of cards: one that says how this works, one for each check in the plan, and one called "Worth a look" listing anything else it noticed. The cards come as pictures in the chat (phone mode, the default); started as `evaluator "desktop"` they also open as one page beside the terminal. After the last card it asks one question: what happens next.

![The running app placed next to the evaluator's question](images/17-evaluator-beside-question.png)

In desktop mode, if you see only the terminal, the page of cards may be behind it. Look at the taskbar for a new browser window. To try the app yourself, type "show me the app live" and the evaluator opens it beside the terminal and waits for your words.

Pick "Ship it", "Back to the worker", "Back to the planner" or "Show me more", or type what you think in your own words: what you type is the verdict. The evaluator carries it out and writes your words and a verdict to `plans/EVAL.md`. To read it, type `/exit`, then:

```
head -20 plans/EVAL.md
```

![head -20 plans/EVAL.md: the first line is the title, the second is Verdict: ship](images/18-eval-md.png)

If you see `No such file or directory`, the evaluator did not finish. Run `claude --agent evaluator "."` again and answer its questions to the end.

## 3. What the verdicts mean

| Verdict | Meaning | What you do |
|---|---|---|
| `ship` | Everything works. You are done. | Nothing. Enjoy the app. |
| `rerun worker` | Close, but some things need fixing. The list is in `plans/EVAL.md`. | `/exit`, then `claude --agent worker "."` again, then the evaluator again. |
| `replan` | What you asked for changed in a big way. The evaluator ends with the planner command to run. | `/exit`, then `claude --agent planner "Replan based on plans/EVAL.md"`, and answer its questions. |

Small changes you ask the evaluator for go into the spec under `## Amendments`. The worker picks them up on its next run.

## 4. The files in `plans/`

| File | Written by | What it is |
|---|---|---|
| `plans/PLAN.md` | planner | The spec: the ask, the facts, the acceptance criteria. Amendments are added at the bottom by the evaluator. |
| `plans/research/` | planner | Its research findings, one heading each, when it looked something up. |
| `plans/WORKER_NOTES.md` | worker | Each criterion met or not, what it observed, how to launch the app, and `## Denied`. A relaunched worker reads its `## Waiting` or `## Stopped at usage limit` section first. |
| `plans/EVAL.md` | evaluator | What each check showed, the verdict, what to fix next in your words, and a "Worth a look" list of optional things. Removed once a `ship` verdict is recorded in the worker's notes. |
| `plans/archive/` | planner, evaluator | Older plans and evals, moved aside when a new one is written. |

`plans/` is usually in `.gitignore`, so these files stay on your machine unless you choose to commit them.

## 5. A worked example

[`examples/first-project`](https://github.com/Gidntsquia/claude-config/tree/main/examples/first-project) is a tip calculator built this way. Its `plans/` folder is committed, so you can read the spec, the worker's notes and the evaluator's verdict. Its README says how to run it and how to replay the loop in a fresh folder.

## 6. Where the helper comes in

```
claude --agent helper
```

The helper asks where you are (never used Claude Code, first project, stuck, or a question) and guides one step at a time. It answers only from the agent files, this wiki and the official docs, and tells you when it cannot find an answer.

Before the first agent run it offers to open a second terminal in your project folder with the command already typed (`claude --agent planner "."`, or your idea in the quotes). You only press Enter.

![The second terminal with claude --agent planner "." typed and not yet run](images/19-second-terminal.png)

If you see no new window, the helper tells you the command. Copy it into a terminal of your own in the project folder.

Next: the [Cheat Sheet](Cheat-Sheet) for the whole loop on one screen, and the [Workflow](Workflow) page for what each agent promises in its own words.
