# Getting Started

This page takes you from nothing installed to your first finished app, using three agents that take turns: the **planner** writes down what to build, the **worker** builds it, the **evaluator** shows it to you and asks whether it works. A fourth agent, the **helper**, sits beside you and answers questions; start it with `claude --agent helper` whenever you are unsure.

Words in **bold** the first time they appear are explained in the [Glossary and FAQ](Glossary-and-FAQ).

## 1. Install

You need a **terminal** (a window where you type commands) and [Claude Code](https://code.claude.com/docs/en/overview) installed. Check:

```
claude --version
```

If that prints a version number, Claude Code is installed. Then get the agents:

```
git clone https://github.com/Gidntsquia/claude-config ~/files/claude-config
cd ~/files/claude-config
./install.sh
ls ~/.claude/agents
```

The last command should list `planner.md`, `worker.md`, `evaluator.md` and `helper.md`.

## 2. Make a folder for the app

Each project lives in its own folder. The agents read and write files there and nowhere else.

```
mkdir -p ~/files/tip-calculator
cd ~/files/tip-calculator
```

The first time an agent starts in a new folder, Claude Code asks whether you trust it. Pick **Yes**.

## 3. Run the loop

Three commands, one after the other, each from inside the project folder. Each one starts its own Claude Code session; when an agent says it is finished, type `/exit` to leave it, then type the next command.

### The planner asks you questions

```
claude --agent planner "A tip calculator: type a bill and a tip percent, see the tip and the total"
```

The planner asks a few menu questions. Each option is a suggestion; the one marked **(Recommended)** is a safe pick. Press the option's number to choose it, and press Enter to move on.

![The planner asking its menu questions](images/planner-questions.png)

When it finishes it has written `plans/PLAN.md`, the **spec**: a list of what the app must do (its **acceptance criteria**). Type `/exit`.

### The worker builds it

```
claude --agent worker "."
```

The worker reads the spec and builds the app. It may ask for permission to run a command; read what it wants to run and say yes when it is inside your project folder. It ends by listing each acceptance criterion as met or not and telling you to run the evaluator.

![The worker finishing and handing off to the evaluator](images/worker-done.png)

Type `/exit`.

### The evaluator shows you the app

```
claude --agent evaluator "."
```

The evaluator asks if you are ready, then opens the app in a window **beside** its question and asks whether it works. It moves windows on purpose so you can see both at once.

![The running app placed next to the evaluator's question](images/evaluator-beside-question.png)

Answer honestly: **Works**, **Doesn't work**, or **Not what I meant**. The evaluator writes your answers and a verdict to `plans/EVAL.md`.

![plans/EVAL.md after a ship verdict](images/eval-md.png)

## 4. What the verdicts mean

| Verdict | Meaning | What you do |
|---|---|---|
| `ship` | Everything works. You are done. | Nothing. Enjoy the app. |
| `rerun worker` | Close, but some things need fixing. The list is in `plans/EVAL.md`. | `/exit`, then `claude --agent worker "."` again, then the evaluator again. |
| `replan` | What you asked for changed in a big way. | `/exit`, then `claude --agent planner "."` and answer its questions again. |

Small changes you ask for during the evaluator's questions go straight into the spec under `## Amendments`; the worker picks them up on its next run.

## 5. The files in `plans/`

| File | Written by | What it is |
|---|---|---|
| `plans/PLAN.md` | planner | The spec: the ask, the facts, the acceptance criteria. Amendments are added at the bottom by the evaluator. |
| `plans/WORKER_NOTES.md` | worker | Each criterion met or not, what it observed, and how to launch the app. |
| `plans/EVAL.md` | evaluator | Your answers to each criterion and the verdict. Removed once a `ship` verdict is recorded in the worker's notes. |

`plans/` is usually in `.gitignore`, so these files stay on your machine unless you choose to commit them.

## 6. A worked example

[`examples/first-project`](https://github.com/Gidntsquia/claude-config/tree/main/examples/first-project) is a tip calculator built exactly this way, with its `plans/` folder committed so you can read the spec, the worker's notes and the evaluator's verdict. Its README says how to run it and how to replay the loop in a fresh folder.

## 7. Where the helper comes in

```
claude --agent helper
```

The helper asks where you are (never used Claude Code, first project, stuck, or just a question) and guides one step at a time. It answers only from the agent files, this wiki and the official docs, and tells you when it cannot find an answer. Before the first agent run it offers to open a second terminal with the command already typed, so you only press Enter.

![The second terminal with the planner command typed and not yet run](images/terminal-opened.png)

Next: the [Cheat Sheet](Cheat-Sheet) for the whole loop on one screen, and the [Workflow](Workflow) page for what each agent promises in its own words.
