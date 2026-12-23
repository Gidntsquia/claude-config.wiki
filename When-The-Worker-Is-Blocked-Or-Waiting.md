# When the Worker Is Blocked or Waiting

The [Workflow](Workflow) page says what the worker does on a normal run. This page covers the four cases where building is held up: a refused command, a launch over the limit, a result that needs time, and the end of your usage.

## Blockers

A step counts as blocked only with the command it ran and the error it got. When a permission prompt or the auto-mode classifier refuses a command, the worker does three things before it reports the step as blocked:

1. It writes the command and the reason under `## Denied` in `plans/WORKER_NOTES.md`.
2. It tries at least two other ways to reach the same result.
3. It builds everything that does not depend on that step.

## usage-guard

A hook counts the worker's expensive launches. It stops more than 2 headless `claude` runs or 3 subagents at once, and a blocked launch ends with the smaller command to run in its place. Before its first launch the worker writes a launch plan in its notes. A launch past that plan or past 30 a day per project, a direct `claude -p` on opus or fable, and an edit of a guarded file are refused too, each with the `guard allow` line you can run in your own terminal. Nothing asks Yes/No and nothing waits for you: a refusal ends that one call, the worker notes it under `## Waiting on you` in its notes and goes on with the rest. Reading the guard's files, a worktree's own copy of the guard, and a script that makes its own home folder are not stopped. After each launch the worker sees a line like `usage-guard: 5/30 used today, 25 left`, with a warning at 24 and at 29. You check or lift the limit with `guard status`, `guard allow 2h` and `guard usage`.

## When only waiting is left

Sometimes every open criterion needs time, such as a long run or a scrape. The worker then schedules its own relaunch for when the result can first be read. It appends a `## Waiting` section to `plans/WORKER_NOTES.md` saying what is running and when the relaunch fires, and the section's heading carries the time in ET. It ends with the `scheduled #N: ...` line run-agent printed. The relaunched worker reads that section first.

## At the usage limit

When your plan's usage runs out mid-task, the worker writes `Done:`, `In progress:` and `Next:` and pipes them to `run-agent.sh --handoff`. That adds a `## Stopped at usage limit` section to the notes and schedules a fresh worker for when the window resets. Its last message is at most six lines with the `Note:`, `Commit:` and `Relaunch:` lines the script printed.

Back to [Workflow](Workflow).
