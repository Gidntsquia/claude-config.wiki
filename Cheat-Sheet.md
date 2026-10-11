```
idea ─▶ planner ─▶ PLAN.md ─▶ worker ─▶ app + WORKER_NOTES.md ─▶ evaluator ─▶ EVAL.md
          ▲ verdict: replan           ▲ verdict: rerun worker                   │
          └───────────────────────────┴──────────────────────  verdict: ship ─▶ done 🎉

claude --agent planner "<your idea>"                    8 menu questions → plans/PLAN.md
claude --agent worker "."                               builds the app → plans/WORKER_NOTES.md
claude --agent evaluator "."                            windows beside its questions → plans/EVAL.md
claude --agent worker "."                               ↻ when EVAL.md says: rerun worker
claude --agent planner "Replan based on plans/EVAL.md"  ↻ when EVAL.md says: replan
claude --agent helper                                   stuck? ask it, in a second terminal
```
Run each from your project folder; `/exit` leaves a finished agent before you type the next one.

**`/compact` vs `/clear`** — `/compact` = same task, shorter memory: mid-task when a session runs long, and **always before a break of an hour or more or a model/effort switch** (cheap while the cache is warm). `/clear` = new task, blank slate, free. Would you have to re-explain the project? `/clear`; otherwise `/compact`. Agent runs start fresh on their own.

**Five biggest pitfalls**
1. **Back after an hour without `/compact`** — cold cache: the whole chat is re-read at full price.
2. **One giant session for everything** — effectiveness falls with context length, cost climbs faster; `plans/` is the memory.
3. **Answering the planner vaguely** — it only knows what you pick; the recommended option is fine.
4. **Fixing things by hand between runs** — tell the worker (what you type wins over the plan) or the evaluator instead.
5. **Panicking at a permission prompt or a moving window** — the evaluator moves windows by design; a prompt means it asks first.
