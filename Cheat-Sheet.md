```
idea ─▶ planner ─▶ PLAN.md ─▶ worker ─▶ app + WORKER_NOTES.md ─▶ evaluator ─▶ EVAL.md ─▶ ship 🎉
          ▲ verdict: replan ─────────────▲ verdict: rerun worker ─────────────────────┘
claude --agent planner "<your idea>"                    8 menu questions → plans/PLAN.md
claude --agent worker "."                               builds the app → plans/WORKER_NOTES.md
claude --agent evaluator "."                            windows beside its questions → plans/EVAL.md
claude --agent worker "."                               ↻ when EVAL.md says: rerun worker
claude --agent planner "Replan based on plans/EVAL.md"  ↻ when EVAL.md says: replan
```
Run these in your project folder; `/exit` leaves a finished agent. **`/compact`** = same task, shorter memory: long session, and always before an hour-plus break. **`/clear`** = new task, free.

- [ ] Windows only: WSL installed, Terminal opens an Ubuntu tab ([Setting Up WSL](Setting-Up-WSL))
- [ ] Terminal open; `claude --version` prints a version (else [install it](https://code.claude.com/docs/en/setup))
- [ ] `claude` once: pick **Claude account with subscription**, sign in in the browser, `/exit`
- [ ] `git clone https://github.com/Gidntsquia/claude-config && cd claude-config && ./install.sh`
- [ ] `claude --agent helper` (in a second terminal when stuck) shows its menu; [full setup page](Setting-Up-Claude-Code)

**Pitfalls:** **1.** An hour away without `/compact`: cold cache, full price. **2.** One giant session: start fresh per task. **3.** Vague planner answers: pick the recommended option. **4.** Don't hand-fix between runs; tell the worker. **5.** Permission prompts and moving windows are normal.
Next: [Getting Started](Getting-Started), the loop with pictures.
