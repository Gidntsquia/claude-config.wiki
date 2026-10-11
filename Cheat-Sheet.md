```
idea ─▶ planner ─▶ PLAN.md ─▶ worker ─▶ app + WORKER_NOTES.md ─▶ evaluator ─▶ EVAL.md
          ▲ verdict: replan           ▲ verdict: rerun worker                   │
          └───────────────────────────┴──────────────────────  verdict: ship ─▶ done 🎉
claude --agent planner "<your idea>"                    8 menu questions → plans/PLAN.md
claude --agent worker "."                               builds the app → plans/WORKER_NOTES.md
claude --agent evaluator "."                            windows beside its questions → plans/EVAL.md
claude --agent worker "."                               ↻ when EVAL.md says: rerun worker
claude --agent planner "Replan based on plans/EVAL.md"  ↻ when EVAL.md says: replan
```
Run these in your project folder; `/exit` leaves a finished agent; stuck? `claude --agent helper` in a second terminal. **`/compact`** = same task, shorter memory: when a session runs long, and **always before a break of an hour or more or a model switch**. **`/clear`** = new task, free. Must you re-explain the project? `/clear`; otherwise `/compact`.

**Setup checklist** ([the long version](Setting-Up-Claude-Code)):
- [ ] Terminal open (macOS: `Cmd+Space`, Terminal · Windows: Start, Terminal · Linux: `Ctrl+Alt+T`); `claude --version` prints a version, else [install](https://code.claude.com/docs/en/setup)
- [ ] `claude` once: pick **Claude account with subscription**, sign in in the browser, then `/exit`
- [ ] `git clone https://github.com/Gidntsquia/claude-config && cd claude-config && ./install.sh`
- [ ] `ls ~/.claude/agents` lists four files and `claude --agent helper` shows its "Where are you?" menu

**Pitfalls:** **1.** Back after an hour without `/compact`: cold cache, everything re-read at full price. **2.** One giant session for everything: effectiveness falls, cost climbs; `plans/` is the memory. **3.** Vague answers to the planner: it only knows what you pick; the recommended option is fine. **4.** Fixing things by hand between runs: tell the worker (what you type wins) or the evaluator. **5.** A permission prompt or a moving window is normal: windows move by design; a prompt means it asks first.
Next: [Getting Started](Getting-Started) for the loop with pictures.
