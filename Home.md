# claude-config Wiki

Welcome to the claude-config wiki, a beginner's guide to the planner, worker and evaluator workflow.

Start here: on Windows, do [Setting Up WSL](Setting-Up-WSL), then [Setting Up Claude Code](Setting-Up-Claude-Code). On a Mac or Linux, start at [Setting Up Claude Code](Setting-Up-Claude-Code).

- [Setting Up WSL](Setting-Up-WSL): Windows only. Turn on WSL, create your Ubuntu user, make Terminal open an Ubuntu tab.
- [Setting Up Claude Code](Setting-Up-Claude-Code): Mac and Linux start here. On Windows do it after Setting Up WSL. Install, sign in, first run, permissions.
- [Install This Config Repo](Install-This-Config-Repo): install this repo with one sentence or by hand, and check it.
- [Getting Started](Getting-Started): your first project step by step with screenshots.
- [Workflow](Workflow): what each agent does, writes and never does, in its own words.
- [When the Worker Is Blocked or Waiting](When-The-Worker-Is-Blocked-Or-Waiting): refused commands, the usage guard, long waits and the usage limit.
- [How the Evaluator Opens Items](How-The-Evaluator-Opens-Items): hidden windows, file pages, and what each failed-open line means.
- [Cheat Sheet](Cheat-Sheet): the loop, the commands, `/compact` and `/clear`, the five biggest pitfalls.
- [Glossary and FAQ](Glossary-and-FAQ): plain definitions and the questions beginners ask.
- [The Golden Context Window](The-Golden-Context-Window): why short sessions cost less, the cache rules, when to `/compact`.
- [Features](Features): every agent, skill and install option in detail.
- [Updating](Updating): move an older install to the latest release and keep your own edits.
- [Context Trimming](Context-Trimming): settings that cut what loads into every session, and how to undo them.
- [Release 1.3 Details](Release-1.3-Details): the long form of the v1.3.0 notes, with the Full log.

Stuck or curious? Open a second terminal and run `claude --agent helper`. It asks where you are and helps from there.

## Status line

![The status line showing the project name, git branch, model, and 5-hour usage](statusline.png)

### Plane theme

Prefer a plane to the squid? Add `export CLAUDE_STATUSLINE_THEME=plane` to your shell profile (or run `./install.sh --statusline plane`), then open a new terminal. The squid becomes ✈️ and the easter eggs turn into aviation ones. Run `bash ~/.claude/statusline.sh --preview plane` to see them all.

![The status line with the plane theme: a plane before the project name](plane-statusline.png)

Next: [Setting Up WSL](Setting-Up-WSL) (Windows) or [Setting Up Claude Code](Setting-Up-Claude-Code) (Mac/Linux) if nothing is installed yet, otherwise [Getting Started](Getting-Started).
