# Glossary and FAQ

## Glossary

- **Terminal**: the black window where you type commands. On Windows this setup uses Windows Terminal running Linux (WSL); on a Mac, Terminal or iTerm2.
- **Claude Code**: a program that runs in the terminal. You tell it what you want in plain words; it reads, writes and runs code for you.
- **Agent**: a Claude Code session with a fixed set of instructions and a fixed job. Here there are eight. Planner, worker, evaluator and helper run the main loop; researcher, report-writer, report-checker and assistant do side jobs. `claude --agent <name>` starts one.
- **Spec**: the written description of what to build and how to tell it is right. The planner writes it to `plans/PLAN.md`.
- **Acceptance criterion**: one checkable sentence in the spec, e.g. "the total updates as you type". The worker builds until each is met; the evaluator checks each one.
- **Verdict**: the evaluator's one-word result in `plans/EVAL.md`: `ship` (done), `rerun worker` (fix what is listed), or `replan` (go back to the planner).
- **`plans/`**: the folder the agents use to pass notes to each other: `PLAN.md`, `WORKER_NOTES.md`, `EVAL.md`, and `archive/`. Git ignores it on purpose.
- **Token**: the unit the AI reads and writes text in, roughly three-quarters of a word. You pay by tokens, in both directions.
- **Context window**: everything the AI can see right now: its instructions, your messages, its replies, files it read. It has a fixed size and it is re-sent with every message.
- **Cache (prompt cache)**: the API's short-term memory of your conversation. While it is warm, re-sending the conversation costs a fraction of the full price. It goes cold after an hour of inactivity on a subscription (5 minutes on an API key or usage credits).
- **`/compact`**: replaces the conversation so far with a short summary. Same task, shorter memory.
- **`/clear`**: starts a brand-new conversation. Costs nothing.
- **Repo / git / commit**: git is the tool that keeps a history of your files; a repo is a folder it tracks; a commit is one saved snapshot. The worker commits as it goes.
- **Permission prompt**: Claude Code asking "may I run this?" before an action outside its usual set.

## The golden context window

The first few messages of a conversation are where the AI is sharpest and cheapest. Every message you send re-sends everything before it, so **effectiveness falls roughly in proportion to context length (O(n)) while cost grows roughly with its square (O(n²))**: each turn costs the whole history again, and there are more turns. Staying low in the context, in that "golden" zone, gives the best result per token. `/clear` gets you there with a blank slate; `/compact` gets you there with a summary written for you. The planner → worker → evaluator loop is built around this: each agent starts fresh with a one-line ask, and `plans/` carries the memory between runs.

Habits: start every agent run fresh with a one-line ask; keep sessions short; `/compact` mid-task when it runs long; `/clear` for a new task.

## The cache rules

From the official docs ([How Claude Code uses prompt caching](https://code.claude.com/docs/en/prompt-caching), [Manage costs](https://code.claude.com/docs/en/costs)):

- **What warms it**: every normal message. Claude Code re-sends the whole conversation each time, and the part that has not changed (the prefix) is read from cache at the cached-token rate. Each request that hits the cache resets the timer.
- **Lifetime**: the cache expires after a period of inactivity. **One hour** for the main conversation on a Claude subscription within plan usage; **five minutes** on an API key, a cloud provider, or once a subscription is drawing on usage credits. Source: https://code.claude.com/docs/en/prompt-caching#cache-lifetime ("Main conversation | One hour | Five minutes").
- **What invalidates it**: a break longer than the lifetime; switching model (`/model`: "Each model has its own cache"); changing effort on most models (on Opus 5.5, Sonnet 5.5, Haiku 5.5 and Fable 5.1 with a subscription or API key, effort changes keep the cache since v2.1.260); turning on fast mode; connecting or removing an MCP server; `/compact` itself (by design); accumulating many images; upgrading Claude Code.
- **What it costs when it misses**: "your first message after a break longer than the cache lifetime misses the cache and reprocesses your full context" at the full input-token price. That is the expensive-input-tokens problem.
- **So: `/compact` before a break of an hour or more, and before switching model or effort.** `/compact` while the cache is warm reads your history from cache and writes a short summary; the next message re-reads only the summary. `/compact` after the cache is already cold is the most expensive case ("there is no cache left to read, so the summarization request reprocesses the full history").
- `/clear` costs nothing. `/usage` shows a `Prompt cache (main)` line (warm or cold, hit rate). `/context` shows what is filling the window. Auto-compact runs on its own near the window limit; choosing the moment yourself (a natural break) is cheaper.

## The explanation that started this (verbatim)

> Compact and resetting context are very similar, and both are excellent. Both help mitigate the O(n) effectiveness vs O(n^2) cost of context problem by getting you low-to-the-ground in the “golden context window” as I call it (I.e the first few messages in a chat). Resetting context is the hammer. It totally resets everything, which gives you the most golden context possible. This is ideal for basically every scenario—the one catch is that YOU have to write the golden context in the first message. That can be annoying. Enter—“compact.” The idea of “compact” is that it resets the context, and then for a low cost writes the initial golden context message for you by summarizing the context of the previous chat. This is simply very convenient. In theory, it’d be more token efficient to write the golden context yourself every time, but practically the cost of compact is so cheap and it saves so much time that it’s clearly worth it. Thus, the key to deciding which one to use is whether you feel like writing the golden context or not. That means if you’re starting a totally new task where you’ll have to explain it yourself anyways, resetting or “clearing” context is best. But, if you’re in the middle of a project, or you’re implementing a plan (I.e why the planner is so nice) then compacting is best. Anthropic says to compact when you’re doing a “different task” in the same project. I.e I implement a new UI for the deadlock build optimizer, and now I want to increase build agreement rates with top players—compacting in between these tasks means I don’t have to explain what project we’re in or where to find the relevant files. Generally, I spam compacts because I love being in the golden context window—where effectiveness to cost ratio is best.
> As an aside, it’s important to compact whenever you plan to leave a session for 1 hour or more, or if you want to switch models / effort. This is because writing a new message after 1 hour has passed or switching models/effort will invalidate the cache, enter the entire message history as expensive input tokens instead of cache read tokens, and thus be very expensive. If you compact before hand, then you only pay the input token cost on the much smaller compacted context, which is the best we can do

## FAQ: the questions beginners ask

**What is compact?** `/compact` replaces the conversation so far with a short summary and carries on. Same task, much shorter memory, so each later message is cheaper and the AI is sharper. (Cheat Sheet; docs: prompt-caching → Compacting the conversation.)

**What is clear?** `/clear` throws the conversation away and starts a new one. It costs nothing. (docs: costs → "When you want a fresh start instead of continuity, `/clear` costs nothing".)

**Which should I use?** Would you have to re-explain the project anyway? Then `/clear`. Still in the middle of the same project or plan? `/compact`. Between agent runs in this workflow you don't need either: each `claude --agent …` command starts fresh, and `plans/` holds the memory. (Cheat Sheet; verbatim explanation above.)

**I'm leaving for lunch, what do I do?** Type `/compact` in any session you'll come back to. After an hour away the cache is cold, and your first message back would re-read the whole conversation at full price; after a compact it re-reads only the summary. (Cache rules above; docs: costs → "Cache misses".)

**The worker hit the usage limit.** It writes what is done, in progress and next, and pipes that to `run-agent.sh --handoff worker`, which schedules a fresh worker for when the window resets, adds a `## Stopped at usage limit` section to `plans/WORKER_NOTES.md` and commits; the relaunched worker reads that section first (if it says `not scheduled`, run `/run-agent worker after window` yourself). When only waiting is left (a long run), the worker schedules its own relaunch with the `mcp__run-agent__schedule` tool and adds a `## Waiting` section instead. (worker.md "At the usage limit" and "When your turn ends".)

**The worker says it's done, now what?** In tmux, type the `/run-agent evaluator "."` line its last message ends with; it replaces the worker's session. Elsewhere, type `/exit`, then `claude --agent evaluator "."`, the last of those three lines. (Workflow → The worker → How it ends.)

**The evaluator said "rerun worker".** Type `/exit`, then `claude --agent worker "."` again. It reads `plans/EVAL.md` first and fixes what it lists. (USAGE.txt; worker.md: "If `plans/EVAL.md` exists, fix what it lists first.")

**The evaluator said "replan".** Run `claude --agent planner "Replan based on plans/EVAL.md"`. The planner carries over what was unmet and what you said. (evaluator.md step 8; planner.md step 1.)

**It asked me for permission, should I say yes?** Read what it wants to run. For building, installing into or running your own project, yes is fine. If it names a folder outside your project or you don't understand it, paste it to the helper first. (Cheat Sheet pitfall 5; docs: permission-modes.)

**Where is my app?** In the project folder you ran the agents from. `plans/WORKER_NOTES.md` ends with how to launch it (for a web app, usually `bun run dev` and a `localhost` address to open in the browser). (worker.md Housekeeping.)

**What is plans/?** The agents' shared notebook: `PLAN.md` (the spec), `WORKER_NOTES.md` (what was built and how to run it), `EVAL.md` (the verdict), `archive/` (old ones). Git ignores it. (USAGE.txt; Workflow → files.)

**How do I change something small?** (a colour, a label, a bug) Tell the evaluator when it asks; it adds an `## Amendments` entry to `PLAN.md` and the verdict is rerun worker. Or tell the worker directly while it runs: what you type to it wins over the plan. (evaluator.md "Small"; worker.md "Who you answer to".)

**How do I change something big?** (a redesign, a new feature) Tell the evaluator; it records your words and gives the verdict replan. Then `claude --agent planner "Replan based on plans/EVAL.md"`. (evaluator.md "Big".)

**What does the planner's menu mean?** Each question is one decision about your app, with 4 concrete options; the recommended one is marked. Pick a number, or "Type something" to write your own. Two rounds of four, then "Submit answers". The planner ends by naming `plans/PLAN.md` and the worker command. (planner.md step 3 and 5.)

**Can I close the helper?** Yes, any time; it holds nothing the agents need. Everything lives in `plans/`. Start it again with `claude --agent helper`.

**What is a token?** The unit the AI reads and writes text in, about three-quarters of a word. Costs and limits are counted in tokens. (Glossary.)

**Why is it slow?** Usually one of: the worker is building (minutes are normal; the spinner shows it is working); the first message after a long break (cold cache, the whole conversation is re-read); a very long session (every message re-sends everything). `/compact` or `/clear` fixes the last two. (docs: costs → "Why usage climbs in a long session".)

**What is the "trust this folder" question?** Claude Code asks once per new folder whether you trust the code in it before it reads or runs anything there. For a folder you just made, choose "Yes, I trust this folder".

**The "New MCP server found in this project" question keeps coming back.** In a fresh folder that is not a git repo, Claude Code ignores `.claude/settings.local.json` when deciding MCP approval, so your answer is never kept. Fix: run `git init` in the folder, add `.claude/settings.local.json` to `.gitignore`, start `claude` again and answer the one-time "trust this folder" prompt. After that the MCP approval sticks. Planners: when a plan sets up a fresh folder, include the `git init` step. (Seen on Claude Code 2.1.309.)

**Can I keep the helper open while the agents run?** Yes, that is the idea: helper in one terminal, agents in another. The helper can open that second terminal for you with the next command typed in but not run.

Next: [Getting Started](Getting-Started) to run the loop, or `claude --agent helper` to ask anything else.
