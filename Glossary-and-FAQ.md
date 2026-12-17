# Glossary and FAQ

## Glossary

- Terminal: the black window where you type commands. On Windows this setup uses Windows Terminal running Linux (WSL). On a Mac it uses Terminal or iTerm2.
- Claude Code: a program that runs in the terminal. You tell it what you want in plain words, and it reads, writes and runs code for you.
- Agent: a Claude Code session with a fixed set of instructions and a fixed job. Here there are eight. Planner, worker, evaluator and helper run the main loop. Researcher, report-writer, report-checker and assistant do side jobs. `claude --agent <name>` starts one.
- Spec: the written description of what to build and how to tell it is right. The planner writes it to `plans/PLAN.md`.
- Acceptance criterion: one checkable sentence in the spec, e.g. "the total updates as you type". The worker builds until each is met. The evaluator shows a card for each of the plan's `## Done when` checks.
- Verdict: the evaluator's result in `plans/EVAL.md`. It is `ship` (the evaluator commits and pushes), `rerun worker` (fix what is listed), or `replan` (go back to the planner). You give it by picking a next step or typing your own words.
- `plans/`: the folder the agents use to pass notes to each other. It holds `PLAN.md`, `WORKER_NOTES.md`, `EVAL.md`, and `archive/`. Git ignores it on purpose.
- Token: the unit the AI reads and writes text in, roughly three-quarters of a word. You pay by tokens, in both directions.
- Context window: everything the AI can see right now, which is its instructions, your messages, its replies and the files it read. It has a fixed size and it is re-sent with every message.
- Cache (prompt cache): the API's short-term memory of your conversation. While it is warm, re-sending the conversation costs a fraction of the full price. It goes cold after an hour of inactivity on a subscription (5 minutes on an API key or usage credits).
- `/compact`: replaces the conversation so far with a short summary. Same task, shorter memory.
- `/clear`: starts a brand-new conversation. Costs nothing.
- Repo, git, commit: git is the tool that keeps a history of your files. A repo is a folder it tracks. A commit is one saved snapshot. The worker commits as it goes.
- Permission prompt: Claude Code asking "may I run this?" before an action outside its usual set.

## The golden context window

This section, the cache rules and the explanation that started this are on their own page, [The Golden Context Window](The-Golden-Context-Window). It says why short sessions are sharper and cheaper, how long the cache lasts, and when to `/compact`.

## FAQ: the questions beginners ask

Each answer ends with where it comes from.

### What is compact?

`/compact` replaces the conversation so far with a short summary and carries on. It is the same task with a much shorter memory, so each later message is cheaper and the AI is sharper. (Cheat Sheet; docs: prompt-caching, "Compacting the conversation".)

### What is clear?

`/clear` throws the conversation away and starts a new one. It costs nothing. (docs: costs, "When you want a fresh start instead of continuity, `/clear` costs nothing".)

### Which should I use?

If you would have to re-explain the project anyway, use `/clear`. If you are still in the middle of the same project or plan, use `/compact`. Between agent runs in this workflow you don't need either. Each `claude --agent …` command starts fresh, and `plans/` holds the memory. (Cheat Sheet; the verbatim explanation on The Golden Context Window.)

### I'm leaving for lunch, what do I do?

Type `/compact` in any session you'll come back to. After an hour away the cache is cold, and your first message back would re-read the whole conversation at full price. After a compact it re-reads only the summary. (The cache rules; docs: costs, "Cache misses".)

### The worker hit the usage limit.

It writes what is done, in progress and next, and pipes that to `run-agent.sh --handoff worker`. The script schedules a fresh worker for when the window resets, adds a `## Stopped at usage limit` section to `plans/WORKER_NOTES.md` and commits. The relaunched worker reads that section first. If the section says `not scheduled`, run `/run-agent worker after window` yourself.

When only waiting is left (a long run), the worker schedules its own relaunch with the `mcp__run-agent__run` tool (with an `at` time) and adds a `## Waiting` section. (worker.md "At the usage limit" and "When your turn ends".)

### The worker says it's done, now what?

In tmux, type the `/run-agent evaluator "."` line its last message ends with. It replaces the worker's session. Elsewhere, type `/exit`, then `claude --agent evaluator "."`, with the same name and prompt. If you had told the worker to keep going, it starts the evaluator itself with run-agent's `run` tool. (Workflow, The worker, How it ends.)

### The evaluator said "rerun worker".

Type `/exit`, then `claude --agent worker "."` again. It reads `plans/EVAL.md` first and fixes what it lists. (USAGE.txt; worker.md: "If `plans/EVAL.md` exists, fix what it lists first.")

### The evaluator said "replan".

Run `claude --agent planner "Replan based on plans/EVAL.md"`. The planner carries over what was unmet and what you said. (evaluator.md "Acting on the answer"; planner.md step 1.)

### It asked me for permission, should I say yes?

Read what it wants to run. For building, installing into or running your own project, yes is fine. If it names a folder outside your project or you don't understand it, paste it to the helper first. (Cheat Sheet pitfall 5; docs: permission-modes.)

### Where is my app?

In the project folder you ran the agents from. `plans/WORKER_NOTES.md` ends with how to launch it. For a web app that is usually `bun run dev` and a `localhost` address to open in the browser. (worker.md Housekeeping.)

### What is plans/?

The agents' shared notebook. It holds `PLAN.md` (the spec), `WORKER_NOTES.md` (what was built and how to run it), `EVAL.md` (the verdict) and `archive/` (old ones). Git ignores it. (USAGE.txt; Workflow, the files in `plans/`.)

### How do I change something small?

For a colour, a label or a bug, tell the evaluator when it asks. It adds an `## Amendments` entry to `PLAN.md` and the verdict is rerun worker. You can also tell the worker directly while it runs, because what you type to it wins over the plan. (evaluator.md "Acting on the answer"; worker.md "Who you answer to".)

### How do I change something big?

For a redesign or a new feature, tell the evaluator. It records your words and gives the verdict replan. Then run `claude --agent planner "Replan based on plans/EVAL.md"`. (evaluator.md "Acting on the answer".)

### What does the planner's menu mean?

Each question is one decision about your app, with 4 concrete options, and the recommended one is marked. Pick a number, or "Type something" to write your own. There are two rounds of four, then "Submit answers". The planner ends by naming `plans/PLAN.md` and the worker command. (planner.md step 3 and 5.)

### Can I close the helper?

Yes, any time. It holds nothing the agents need, because everything lives in `plans/`. Start it again with `claude --agent helper`.

### What is a token?

The unit the AI reads and writes text in, about three-quarters of a word. Costs and limits are counted in tokens. (Glossary.)

### Why is it slow?

Usually one of these:

- The worker is building. Minutes are normal, and the spinner shows it is working.
- It is the first message after a long break. The cache is cold and the whole conversation is re-read.
- The session is very long. Every message re-sends everything.

`/compact` or `/clear` fixes the last two. (docs: costs, "Why usage climbs in a long session".)

### What is the "trust this folder" question?

Claude Code asks once per new folder whether you trust the code in it before it reads or runs anything there. For a folder you made yourself, choose "Yes, I trust this folder".

### The "New MCP server found in this project" question keeps coming back.

In a fresh folder that is not a git repo, Claude Code ignores `.claude/settings.local.json` when deciding MCP approval, so your answer is never kept. To fix it:

1. Run `git init` in the folder.
2. Add `.claude/settings.local.json` to `.gitignore`.
3. Start `claude` again and answer the one-time "trust this folder" prompt.

After that the MCP approval sticks. Planners: when a plan sets up a fresh folder, include the `git init` step. (Seen on Claude Code 2.1.309.)

### Can I keep the helper open while the agents run?

Yes, that is the idea: helper in one terminal, agents in another. The helper can open that second terminal for you with the next command typed in but not run.

Next: [Getting Started](Getting-Started) to run the loop, or `claude --agent helper` to ask anything else.
