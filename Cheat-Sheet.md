# Cheat sheet

```
  idea ──▶ planner ──▶ plans/PLAN.md ──▶ worker ──▶ app + WORKER_NOTES.md ──▶ evaluator ──▶ EVAL.md
                ▲                                       ▲                                    │
                │  verdict: replan                      │  verdict: rerun worker              │
                └───────────────────────────────────────┴─────────────────────────────────────┘
                                                                    verdict: ship ──▶ done 🎉
```

**The four commands** (from your project folder; `/exit` leaves a finished agent, then type the next)

| Step | Type this | You get |
|---|---|---|
| 1 | `claude --agent planner "<your idea>"` | 8 menu questions, then `plans/PLAN.md` |
| 2 | `claude --agent worker "."` | the app, built; ends with "run the evaluator" |
| 3 | `claude --agent evaluator "."` | windows open beside its questions; answer Works / Doesn't work / Not what I meant; `plans/EVAL.md` |
| ↻ | `claude --agent worker "."` | when EVAL.md says **rerun worker** |
| ↻ | `claude --agent planner "Replan based on plans/EVAL.md"` | when EVAL.md says **replan** |

Help any time, in a second terminal: `claude --agent helper`

**`/compact` vs `/clear`**

- `/compact`: same task, shorter memory. Use it mid-task when a session runs long, and **always before a break of an hour or more, or before switching model or effort**. Cheap while the cache is warm.
- `/clear`: new task, blank slate. Costs nothing. Use it in your own sessions whenever you'd have to re-explain anyway. (Agent runs start fresh on their own: `/exit`, then the next command.)
- Rule of thumb: would you have to re-explain the project? Then `/clear`. Otherwise `/compact`.

**Five biggest pitfalls**

1. **Coming back after an hour (or switching model) without `/compact` first.** The cache has gone cold, so the whole conversation is re-read at full price. Compact first; then only the short summary is re-read.
2. **One giant session for everything.** Effectiveness drops with context length while cost climbs faster. Start each agent run fresh with a one-line ask; `plans/` is the memory.
3. **Answering the planner vaguely.** It only knows what you pick. The recommended option is fine; "Type something" is for when none fit.
4. **Fixing things by hand between runs.** Tell the worker instead (what you type to it wins over the plan), or tell the evaluator and let it amend the spec.
5. **Panicking at a permission prompt or a moving window.** The evaluator moves windows by design. A permission prompt means the agent is asking first; read it, and yes is fine for building or running your own project.
