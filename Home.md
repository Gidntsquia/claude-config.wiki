# claude-config Wiki

Welcome to the claude-config wiki: a beginner's guide to the planner → worker → evaluator workflow.

**Start here:** Windows → [Setting Up WSL](Setting-Up-WSL), then [Setting Up Claude Code](Setting-Up-Claude-Code) · Mac/Linux → [Setting Up Claude Code](Setting-Up-Claude-Code)

- **[Setting Up WSL](Setting-Up-WSL)**: Windows only: turn on WSL, create your Ubuntu user, make Terminal open an Ubuntu tab.
- **[Setting Up Claude Code](Setting-Up-Claude-Code)**: Mac/Linux start here; on Windows do it after Setting Up WSL. Install, sign in, first run, this repo, permissions.
- **[Getting Started](Getting-Started)**: your first project step by step with screenshots.
- **[Workflow](Workflow)**: what each agent does, writes and never does, in its own words.
- **[Cheat Sheet](Cheat-Sheet)**: one screen: the loop, the commands, `/compact` vs `/clear`, the five biggest pitfalls.
- **[Glossary and FAQ](Glossary-and-FAQ)**: plain definitions, the golden context window, the cache rules, and the questions beginners ask.
- **[Updating](Updating)**: move an older install to the latest release and keep your own edits.
- **[Context Trimming](Context-Trimming)**: settings that cut what loads into every session, and how to undo them.

Stuck or curious? Open a second terminal and run `claude --agent helper`. It asks where you are and helps from there.

## Status line

![The status line showing the project name, git branch, model, and 5-hour usage](statusline.png)

### Plane theme

Prefer a plane to the squid? Add `export CLAUDE_STATUSLINE_THEME=plane` to your shell profile (or run `./install.sh --statusline plane`), then open a new terminal. The squid becomes ✈️ and the easter eggs turn into aviation ones. Run `bash ~/.claude/statusline.sh --preview plane` to see them all.

![The status line with the plane theme: a plane before the project name](plane-statusline.png)

Next: [Setting Up WSL](Setting-Up-WSL) (Windows) or [Setting Up Claude Code](Setting-Up-Claude-Code) (Mac/Linux) if nothing is installed yet, otherwise [Getting Started](Getting-Started).
