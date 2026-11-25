# Updating

To move an older install to the latest release, start `claude` in any folder and paste this sentence:

```
update my claude-config to the latest release, following https://github.com/Gidntsquia/claude-config/blob/main/UPDATING.md
```

Claude finds your clone, tells you what changed, pulls the release, runs `./install.sh` and then `./install.sh --check`. The last line of the check should be `all checks passed`. Restart any Claude Code session that was open, so it loads the new agents and settings.

## What 1.3 adds

1.3 improves the planner, worker and evaluator loop by adding three core features to it: run-agent, phone modes and the usage guard. 1.3 is a release candidate for now, so the sentence above installs v1.2.1 until 1.3 is published.

- run-agent is now a main part of the workflow: each agent ends with the `/run-agent` line that starts the next one in the same tmux pane.
- Phone modes let you run the loop from your phone, with each item sent as a picture in the chat.
- The usage guard reduces token waste by stopping a worker before it starts too many `claude` runs or subagents.
- Planner, worker and evaluator fixes: researcher subagents, a worker that never ends on a question, an evaluator that opens items hidden.
- Stability: updating an install that has your own edits is now tested, and it still needs work.

The rest of this page says what happens to things you changed. They stay.

## How the install is laid out

`./install.sh` symlinks files from the repo into `~/.claude`: the agents, each folder in `skills/`, and, when you chose them, `CLAUDE.md`, `settings.json` and `statusline.sh`. A merged `settings.json` is a real file. Your choices are saved in `~/.claude/claude-config.json`.

So the clone is the config, and changing the clone changes `~/.claude`.

## Your own edits

`~/.claude/CLAUDE.md` and the agents are links into the clone. A line you added to `CLAUDE.md` or to an agent is an uncommitted change in the clone.

Before the pull, Claude runs `git stash push --include-untracked`, which sets every such change aside, new files included. After the pull it runs `git stash pop`, which puts them back on top of the release. Your lines are in the files again and `git stash list` is empty.

If you committed your changes, Claude merges the release into your branch and your commits stay.

## An edit on a line the release also changed

Say you changed a permission rule in `settings.json` and the release changed the same line. `git stash pop` stops and reports a conflict. Nothing is lost at that point, because the stash is still there.

Claude then runs `bin/resolve-kept-edits.py`, which keeps both sides:

- In `settings.json`, a value you changed keeps your value. Every key and list entry the release added is added beside it. A list entry you both changed, such as a hook command, stays one entry with your value, so no hook runs twice. The file still parses as JSON.
- In any other file, your lines and the release's lines both stay, yours first.

It prints `resolved <file>` for each file. If it prints `LEFT <file>`, one side deleted the file or the file is not text. Claude stops and asks you about it.

## A link you replaced with your own file

If you deleted one of the installer's links under `~/.claude` and put your own file or folder there (your own `review-skill`, say), the installer leaves yours alone, byte for byte. The same goes for your own agent, skill or command that has one of the repo's names. The run prints `kept yours: <path> (repo's not installed)`, and `--check` prints `SKIP` for that item. Every other link points into the clone as before.

To take the repo's version, delete yours and run `./install.sh` again.

## Coming from an install before v1.3 on a Mac

An install from September 2026 linked whole folders (`~/.claude/agents`, `commands`, `hooks`) into the clone. It could also set iTerm2 to load its preferences from the clone's `iterm2/` folder, so iTerm2 rewrote files there. v1.3 no longer has that preferences file, and a plain pull would delete it while iTerm2 is using it. UPDATING.md has a section for this, and Claude follows it:

1. It copies `iterm2/com.googlecode.iterm2.plist` to `~/.claude/iterm2-prefs-backup/`.
2. It discards the local changes in `iterm2/`. iTerm2 wrote them, you did not, and the pull stops on them.
3. It pulls, then puts the file back in the clone.
4. It runs `./install.sh` at once, which tells iTerm2 to stop loading preferences from the clone.

Restart iTerm2 afterwards. Once it shows your settings, you can delete both copies of the file.

Don't open a new terminal tab or Claude session between the pull and `./install.sh`. The pull moved or removed files the old links point at, the usage-guard hook among them, and a session started in that gap meets those broken links.

## Moving the clone

Move the folder, then run `./install.sh` from the new path. The installer points every link under `~/.claude` at the new path. It also rewrites the paths in `~/.claude/settings.json` (unless the saved choice is `--settings keep`) and saves the new `repo` in `~/.claude/claude-config.json`. Run it before the next Claude session starts. Until then the links, the hooks among them, point at the old path.

## What no test covers

The tests are `test/install-scenarios.sh`, `skills/run-agent/scripts/test.sh`, `test/real-usage.sh`, `test/docker-install.sh`, `test/iterm2-live.sh`, and the install workflow on ubuntu, macOS, Windows and in a Docker container. They run in throwaway homes on machines with no screen and no login. Four things are out of their reach, and UPDATING.md gives the check to run by hand for each:

- The live login token and real usage numbers. The tests read a fake Keychain item and get a 401 from the usage API.
- Sleep, wake or a reboot while a run is scheduled. The tests never suspend the machine.
- A Keychain dialog in a GUI session. A CI runner cannot show one. The tests only prove every throwaway home has its own keychain and the real search list is unchanged.
- iTerm2 showing the profile. The macOS job opens iTerm2 with its preferences read from the clone, runs the update, and checks the preferences file and the profile file (`test/iterm2-live.sh`). It does not look at the Settings window.

## If something looks wrong

- `./install.sh --check` prints one `PASS`, `FAIL` or `SKIP` line per item. A `FAIL` line names what to fix, and running `./install.sh` again fixes most of them.
- To go back: `git -C ~/.claude-config checkout v1.2.1` (or the version you had), then `./install.sh`.
- The update never runs `git reset --hard`, `git clean` or a forced push, so it has no step that discards your work.

Next: [Context Trimming](Context-Trimming) lists what v1.3.0 turns off by default and how to turn each item back on.
