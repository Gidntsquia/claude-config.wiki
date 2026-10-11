```
idea ─▶ planner ─▶ PLAN.md ─▶ worker ─▶ app + WORKER_NOTES.md ─▶ evaluator ─▶ EVAL.md ─▶ ship 🎉
          ▲ verdict: replan ─────────────▲ verdict: rerun worker ─────────────────────┘
claude --agent planner "<your idea>"                    8 menu questions → plans/PLAN.md
claude --agent worker "."                               builds the app → plans/WORKER_NOTES.md
claude --agent evaluator "."                            windows beside its questions → plans/EVAL.md
claude --agent worker "."                               ↻ when EVAL.md says: rerun worker
claude --agent planner "Replan based on plans/EVAL.md"  ↻ when EVAL.md says: replan
```
Run these in your project folder; `/exit` leaves a finished agent; stuck? `claude --agent helper` in a second terminal. **`/compact`** = same task, shorter memory: long session, and always before an hour-plus break. **`/clear`** = new task, free.

- [ ] Terminal open; `claude --version` prints a version (else [install it](https://code.claude.com/docs/en/setup))
- [ ] `claude` once: pick **Claude account with subscription**, sign in in the browser, `/exit`
- [ ] `git clone https://github.com/Gidntsquia/claude-config && cd claude-config && ./install.sh`
- [ ] `claude --agent helper` shows its "Where are you?" menu ([full setup page](Setting-Up-Claude-Code))

**Pitfalls:** **1.** An hour away without `/compact`: cold cache, full price. **2.** One giant session: `plans/` is the memory; start fresh per task. **3.** Vague planner answers: the recommended option is fine. **4.** Hand fixes between runs: tell the worker or the evaluator instead. **5.** A permission prompt or a moving window is normal: it asks first; windows move by design.
Next: [Getting Started](Getting-Started) for the loop with pictures.
