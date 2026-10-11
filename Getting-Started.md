# Getting Started

This page starts with a terminal open in a folder and Claude Code installed (if not, do [Setting Up Claude Code](Setting-Up-Claude-Code) first). From there it takes you to your first finished app, using three agents that take turns: the **planner** writes down what to build, the **worker** builds it, the **evaluator** shows it to you and asks whether it works. A fourth agent, the **helper**, sits beside you and answers questions; start it with `claude --agent helper` whenever you are unsure.

Words in **bold** the first time they appear are explained in the [Glossary and FAQ](Glossary-and-FAQ).

## 1. Make a folder for the app

Each project lives in its own folder. The agents read and write files there and nowhere else.

```
mkdir -p ~/files/tip-calculator
cd ~/files/tip-calculator
```

The first time an agent starts in a new folder, Claude Code asks whether you trust it. Pick **Yes**.

**You should now see:** the prompt showing `~/files/tip-calculator` (or whatever you named it) and nothing else in the folder yet.

**If instead you see** `No such file or directory`: the `mkdir -p` line did not run; paste both lines again, one at a time, and press Enter after each.

## 2. Run the loop

Three commands, one after the other, each from inside the project folder. Each one starts its own Claude Code session; when an agent says it is finished, type `/exit` to leave it, then type the next command.

### The planner asks you questions

```
claude --agent planner "A tip calculator: type a bill and a tip percent, see the tip and the total"
```

The planner asks a few menu questions. Each option is a suggestion; the one marked **(Recommended)** is a safe pick. Press the option's number to choose it, and press Enter to move on. The tabs above the question show how many questions are left.

![The planner's first menu question with the recommended option selected](images/07-planner-first-menu.png)

**You should now see:** a question with numbered options, the first one marked **(Recommended)**.

**If instead you see** a permission prompt about reading or listing files: press Enter for **Yes**; the planner only reads your folder. If you see `Agent "planner" not found`, the config repo is not installed: go back to [Setting Up Claude Code, section 5](Setting-Up-Claude-Code#5-install-this-config-repo).

When it finishes it has written `plans/PLAN.md`, the **spec**: a list of what the app must do (its **acceptance criteria**). Its last line names the next command.

![The planner's closing line: wrote plans/PLAN.md, build it with the worker](images/08-planner-done.png)

**You should now see:** a line that starts `Wrote plans/PLAN.md` and an empty `❯` prompt below it. Type `/exit`.

**If instead you see** another question: answer it; the planner asks up to eight. If it stops with an error, type `/exit` and run the same planner command again; it continues from what it has.

### The worker builds it

```
claude --agent worker "."
```

The worker reads the spec and builds the app. It may ask for permission to run a command; read what it wants to run and say yes when it is inside your project folder. While it works you see what it is doing and a spinner with the elapsed time; several minutes is normal.

![The worker running: the command it is running and the spinner](images/09-worker-running.png)

**You should now see:** lines describing what it is doing and a spinner line with a time counting up.

**If instead you see** a permission prompt: read the command; if it is inside your project folder press Enter for **Yes**. If the screen is still for more than ten minutes with no spinner, press Enter once; if nothing changes, type `/exit` and run the worker command again.

It ends by listing each acceptance criterion as met or not and telling you to run the evaluator.

![The worker finishing: each criterion listed and the evaluator command named](images/10-worker-done.png)

**You should now see:** a list of criteria, each marked met or not, and a last line that says to run `claude --agent evaluator "."`. Type `/exit`.

**If instead you see** the worker still asking you something: answer it (what you type wins). If it ends with items marked "not done", that is fine: the evaluator will list them in `plans/EVAL.md` for the next worker run.

### The evaluator shows you the app

```
claude --agent evaluator "."
```

The evaluator asks if you are ready, then opens the app in a window **beside** its question and asks whether it works. It moves windows on purpose so you can see both at once.

![The running app placed next to the evaluator's question](images/11-evaluator-beside-question.png)

**You should now see:** the app in its own window on one side of the screen and the evaluator's question with numbered answers on the other.

**If instead you see** only the terminal: the app window may be behind it; look at the taskbar for a new browser window. If the evaluator says it could not open the app, answer **Doesn't work** and say so; that goes into `plans/EVAL.md` for the worker.

Answer honestly: **Works**, **Doesn't work**, or **Not what I meant**. The evaluator writes your answers and a verdict to `plans/EVAL.md`. To read it, type `/exit`, then `head -20 plans/EVAL.md`.

![plans/EVAL.md after a ship verdict](images/12-eval-md.png)

**You should now see:** a `Verdict:` line near the top of `plans/EVAL.md` (`ship`, `rerun worker` or `replan`) and your answers under `## Ask`.

**If instead you see** `No such file or directory`: the evaluator did not finish; run `claude --agent evaluator "."` again and answer its questions to the end.

## 3. What the verdicts mean

| Verdict | Meaning | What you do |
|---|---|---|
| `ship` | Everything works. You are done. | Nothing. Enjoy the app. |
| `rerun worker` | Close, but some things need fixing. The list is in `plans/EVAL.md`. | `/exit`, then `claude --agent worker "."` again, then the evaluator again. |
| `replan` | What you asked for changed in a big way. | `/exit`, then `claude --agent planner "."` and answer its questions again. |

Small changes you ask for during the evaluator's questions go straight into the spec under `## Amendments`; the worker picks them up on its next run.

## 4. The files in `plans/`

| File | Written by | What it is |
|---|---|---|
| `plans/PLAN.md` | planner | The spec: the ask, the facts, the acceptance criteria. Amendments are added at the bottom by the evaluator. |
| `plans/WORKER_NOTES.md` | worker | Each criterion met or not, what it observed, and how to launch the app. |
| `plans/EVAL.md` | evaluator | Your answers to each criterion and the verdict. Removed once a `ship` verdict is recorded in the worker's notes. |

`plans/` is usually in `.gitignore`, so these files stay on your machine unless you choose to commit them.

## 5. A worked example

[`examples/first-project`](https://github.com/Gidntsquia/claude-config/tree/main/examples/first-project) is a tip calculator built exactly this way, with its `plans/` folder committed so you can read the spec, the worker's notes and the evaluator's verdict. Its README says how to run it and how to replay the loop in a fresh folder.

## 6. Where the helper comes in

```
claude --agent helper
```

The helper asks where you are (never used Claude Code, first project, stuck, or just a question) and guides one step at a time. It answers only from the agent files, this wiki and the official docs, and tells you when it cannot find an answer. Before the first agent run it offers to open a second terminal with the command already typed, so you only press Enter.

![The second terminal with the planner command typed and not yet run](images/13-second-terminal.png)

**You should now see:** a new terminal window whose prompt shows your project folder, with the next command typed and the cursor at the end of it.

**If instead you see** no new window: the helper tells you the command instead; copy it into a terminal of your own in the project folder.

Next: the [Cheat Sheet](Cheat-Sheet) for the whole loop on one screen, and the [Workflow](Workflow) page for what each agent promises in its own words.
