# The Golden Context Window

The first few messages of a conversation are where the AI is sharpest and cheapest. This page says why, and what `/compact`, `/clear` and the cache have to do with it. The [Glossary and FAQ](Glossary-and-FAQ) defines the words used here.

## The golden context window

Every message you send re-sends everything before it. So effectiveness falls roughly in proportion to context length (O(n)), while cost grows roughly with its square (O(n²)). Each turn costs the whole history again, and there are more turns.

Staying low in the context, in that "golden" zone, gives the best result per token. `/clear` gets you there with a blank slate. `/compact` gets you there with a summary written for you.

The planner, worker and evaluator loop is built around this. Each agent starts fresh with a one-line ask, and `plans/` carries the memory between runs.

Four habits follow:

- Start every agent run fresh with a one-line ask.
- Keep sessions short.
- `/compact` mid-task when a session runs long.
- `/clear` for a new task.

## The cache rules

From the official docs ([How Claude Code uses prompt caching](https://code.claude.com/docs/en/prompt-caching), [Manage costs](https://code.claude.com/docs/en/costs)).

### What warms it

Every normal message warms the cache. Claude Code re-sends the whole conversation each time, and the part that has not changed (the prefix) is read from cache at the cached-token rate. Each request that hits the cache resets the timer.

### Lifetime

The cache expires after a period of inactivity:

- One hour for the main conversation on a Claude subscription within plan usage.
- Five minutes on an API key, a cloud provider, or once a subscription is drawing on usage credits.

Source: https://code.claude.com/docs/en/prompt-caching#cache-lifetime ("Main conversation | One hour | Five minutes").

### What invalidates it

- A break longer than the lifetime.
- Switching model (`/model`: "Each model has its own cache").
- Changing effort on most models. On Opus 5.5, Sonnet 5.5, Haiku 5.5 and Fable 5.1 with a subscription or API key, effort changes keep the cache since v2.1.260.
- Turning on fast mode.
- Connecting or removing an MCP server.
- `/compact` itself, by design.
- Accumulating many images.
- Upgrading Claude Code.

### What a miss costs

"Your first message after a break longer than the cache lifetime misses the cache and reprocesses your full context" at the full input-token price. That is the expensive-input-tokens problem.

### When to compact

`/compact` before a break of an hour or more, and before switching model or effort.

`/compact` while the cache is warm reads your history from cache and writes a short summary. The next message re-reads only the summary. `/compact` after the cache is already cold is the most expensive case ("there is no cache left to read, so the summarization request reprocesses the full history").

### Commands that show it

- `/clear` costs nothing.
- `/usage` shows a `Prompt cache (main)` line with warm or cold and the hit rate.
- `/context` shows what is filling the window.
- Auto-compact runs on its own near the window limit. Choosing the moment yourself, at a natural break, is cheaper.

## The explanation that started this (verbatim)

> Compact and resetting context are very similar, and both are excellent. Both help mitigate the O(n) effectiveness vs O(n^2) cost of context problem by getting you low-to-the-ground in the “golden context window” as I call it (I.e the first few messages in a chat). Resetting context is the hammer. It totally resets everything, which gives you the most golden context possible. This is ideal for basically every scenario—the one catch is that YOU have to write the golden context in the first message. That can be annoying. Enter—“compact.” The idea of “compact” is that it resets the context, and then for a low cost writes the initial golden context message for you by summarizing the context of the previous chat. This is simply very convenient. In theory, it’d be more token efficient to write the golden context yourself every time, but practically the cost of compact is so cheap and it saves so much time that it’s clearly worth it. Thus, the key to deciding which one to use is whether you feel like writing the golden context or not. That means if you’re starting a totally new task where you’ll have to explain it yourself anyways, resetting or “clearing” context is best. But, if you’re in the middle of a project, or you’re implementing a plan (I.e why the planner is so nice) then compacting is best. Anthropic says to compact when you’re doing a “different task” in the same project. I.e I implement a new UI for the deadlock build optimizer, and now I want to increase build agreement rates with top players—compacting in between these tasks means I don’t have to explain what project we’re in or where to find the relevant files. Generally, I spam compacts because I love being in the golden context window—where effectiveness to cost ratio is best.
> As an aside, it’s important to compact whenever you plan to leave a session for 1 hour or more, or if you want to switch models / effort. This is because writing a new message after 1 hour has passed or switching models/effort will invalidate the cache, enter the entire message history as expensive input tokens instead of cache read tokens, and thus be very expensive. If you compact before hand, then you only pay the input token cost on the much smaller compacted context, which is the best we can do

Back to [Glossary and FAQ](Glossary-and-FAQ).
