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
Run these in your project folder; `/exit` leaves a finished agent. **`/compact`** = same task, shorter memory: mid-task when a session runs long, and **always before a break of an hour or more or a model/effort switch** **`/clear`** = new task, free. Must you re-explain the project? `/clear`; otherwise `/compact`.

**Pitfalls:** **1.** Back after an hour without `/compact` — cold cache, everything re-read at full price. **2.** One giant session for everything — effectiveness falls as context grows, cost climbs; `plans/` is the memory. **3.** Answering the planner vaguely — it only knows what you pick; the recommended option is fine. **4.** Fixing things by hand between runs — tell the worker (what you type wins) or the evaluator. **5.** Panicking at a permission prompt or a moving window — windows move by design; a prompt just means it asks first.
