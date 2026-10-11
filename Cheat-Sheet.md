```
idea ─▶ planner ─▶ PLAN.md ─▶ worker ─▶ app + WORKER_NOTES.md ─▶ evaluator ─▶ EVAL.md
          ▲ verdict: replan           ▲ verdict: rerun worker                   │
          └───────────────────────────┴─────────────────────────────────────────┘
                                                        verdict: ship ─▶ done 🎉
```

| Step | Type this (in your project folder; `/exit` leaves a finished agent) | You get |
|---|---|---|
| 1 | `claude --agent planner "<your idea>"` | 8 menu questions → `plans/PLAN.md` |
| 2 | `claude --agent worker "."` | the app; ends with "run the evaluator" |
| 3 | `claude --agent evaluator "."` | windows beside its questions: Works / Doesn't work / Not what I meant → `plans/EVAL.md` |
| ↻ | `claude --agent worker "."` | when EVAL.md says **rerun worker** |
| ↻ | `claude --agent planner "Replan based on plans/EVAL.md"` | when EVAL.md says **replan** |

Stuck? In a second terminal: `claude --agent helper`

**`/compact` vs `/clear`** — `/compact`: same task, shorter memory; use it mid-task when a session runs long, and **always before a break of an hour or more or before switching model/effort** (cheap while the cache is warm). `/clear`: new task, blank slate, costs nothing. Rule of thumb: would you have to re-explain the project? `/clear`. Otherwise `/compact`. Agent runs start fresh on their own (`/exit`, then the next command).

**Five biggest pitfalls**
1. **Returning after an hour (or switching model) without `/compact`.** The cache is cold, so the whole conversation is re-read at full price.
2. **One giant session for everything.** Effectiveness drops with context length while cost climbs faster. Start each agent fresh; `plans/` is the memory.
3. **Answering the planner vaguely.** It only knows what you pick; the recommended option is fine, "Type something" is for when none fit.
4. **Fixing things by hand between runs.** Tell the worker instead (what you type wins over the plan), or tell the evaluator and let it amend the spec.
5. **Panicking at a permission prompt or a moving window.** The evaluator moves windows by design; a prompt means the agent asks first — yes is fine for your own project.
