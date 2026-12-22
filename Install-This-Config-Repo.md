# Install This Config Repo

This is section 5 of [Setting Up Claude Code](Setting-Up-Claude-Code). It starts with Claude Code installed and signed in, and a project folder at `~/my-first-app`.

The agents (planner, worker, evaluator, helper and nine more) live in this repo. Installing it links them into `~/.claude` so every `claude` session can find them.

You need git, and `git --version` tells you whether it is installed. macOS offers to install it. On Linux use your package manager. On Windows, [Setting Up WSL](Setting-Up-WSL) section 4 installs it. (source: the repo's [README](https://github.com/Gidntsquia/claude-config#readme) and `install.sh`)

## Install with one sentence

In the project folder, start `claude` and paste:

```
Install https://github.com/Gidntsquia/claude-config following its INSTALL.md
```

Claude checks for git, clones the repo to `~/.claude-config`, and asks four questions. If you're not sure, pick the first answer each time, which is the recommended one. It then runs `./install.sh` and `./install.sh --check`, where every line should say PASS or SKIP, and gives you a short tour. Type `/exit` when it's done.

## Manual install

To do it by hand, type each line and press Enter after it:

```
cd ~
git clone https://github.com/Gidntsquia/claude-config ~/.claude-config
cd ~/.claude-config
./install.sh --projects ~/files --terminal --statusline squid --settings merge
./install.sh --check
```

`install.sh` creates symlinks from `~/.claude` into the cloned folder. If you move the folder later, run `./install.sh` from its new place and it points every link there. `./install.sh --help` explains each flag.

## Check the install

Check the agents are there. `ls` lists `evaluator.md helper.md planner.md` and the rest:

```
ls ~/.claude/agents
```

![ls listing the agent files](images/10-ls-agents.png)

Then go back to your project folder and start the helper. It greets you with "Start." on its own:

```
cd ~/my-first-app
claude --agent helper
```

![claude --agent helper asking "Where are you?" ](images/11-helper-menu.png)

If something else happens:

- `ls` prints `No such file or directory`: `install.sh` did not run. Run `cd ~/.claude-config && ./install.sh` and read what it prints.
- `claude --agent helper` says `Agent "helper" not found`: the same fix.
- The helper says the wiki is unreachable: run `uv --version`. The helper's wiki server needs [uv](https://docs.astral.sh/uv/), which `install.sh` names.

Type `/exit` to leave the helper.

## On a Mac

Four things can come up during the install:

- `install.sh` stops with `python3` or `tmux` missing and prints the command for each: `xcode-select --install` for python3 and `brew install tmux` for tmux (Homebrew is at [brew.sh](https://brew.sh)). It changes nothing before it stops, so run the command and then `./install.sh` again.
- If [iTerm2](https://iterm2.com) is installed, the terminal setup adds a profile named "Claude tmux" under Settings > Profiles. Without iTerm2 it skips the profile, and you run `tmux-quad` in Terminal.
- If the prompt shows boxes where icons should be, install the font: `brew install --cask font-jetbrains-mono-nerd-font`.
- If a "Keychain Not Found" window ever appears, click Cancel. Don't click "Reset To Defaults". It makes a new login keychain and can cut you off from your saved passwords.

## If a session says the usage-guard script is missing

If a session prints `usage-guard: script missing ... run ./install.sh`, do what it says: `cd ~/.claude-config && ./install.sh`. This happens after the folder moved or an update stopped halfway, and the installer repairs the links.

To move an older install to the latest release, see [Updating](Updating).

Next: [Setting Up Claude Code, section 6](Setting-Up-Claude-Code#6-permissions-and-safety) shows a permission prompt. After that, [Getting Started](Getting-Started) walks you through your first project.
