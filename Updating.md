# Updating

To move an older install to the latest release, start `claude` in any folder and paste this sentence:

```
update my claude-config to the latest release, following https://github.com/Gidntsquia/claude-config/blob/main/UPDATING.md
```

Claude finds your clone, tells you what changed, pulls the release, runs `./install.sh` and then `./install.sh --check`. The last line of the check should be `all checks passed`. Restart any Claude Code session that was open, so it loads the new agents and settings.

## What 1.3 adds

1.3 makes the planner, worker and evaluator loop better by adding three things to it. 1.3 is a release candidate for now, so the sentence above installs v1.2.1 until 1.3 is published.

- run-agent: when an agent finishes, it prints one line that starts the next agent for you. Paste it and the planner hands over to the worker, or the worker to the evaluator, right away or at a time you pick.
- Phone modes: you can follow and check the work from your phone. The evaluator sends each thing it wants you to look at as a picture in the chat.
- The usage guard: it stops a worker that is about to start too many Claude runs at once, so your allowance lasts longer. It is the first of several guardrails planned.
- Planner, worker and evaluator fixes: the planner looks up facts it doesn't know, the worker keeps going when a command is refused, and the evaluator no longer flashes windows open before you are ready.
- Stability: updating an install that has your own changes is now tested. A few things are still checked by hand, and the changelog's Known issues lists them.

The rest of this page says what happens to things you changed. The short answer: they stay.

## Your own edits

The clone is the config: `~/.claude/CLAUDE.md` and the agents are links into it. So a line you added to `CLAUDE.md` or to an agent is an uncommitted change in the clone.

Before the pull, Claude runs `git stash push --include-untracked`, which sets every such change aside, new files included. After the pull it runs `git stash pop`, which puts them back on top of the release. Your lines are in the files again and `git stash list` is empty.

If you committed your changes instead, Claude merges the release into your branch and your commits stay.

## An edit on a line the release also changed

Say you changed a permission rule in `settings.json` and the release changed the same line. `git stash pop` stops and reports a conflict. Nothing is lost at that point, because the stash is still there.

Claude then runs `bin/resolve-kept-edits.py`, which keeps both sides:

- In `settings.json`, a value you changed keeps your value. Every key and list entry the release added is added beside it. A list entry you both changed, such as a hook command, stays one entry with your value, so no hook runs twice. The file still parses as JSON.
- In any other file, your lines and the release's lines both stay, yours first.

It prints `resolved <file>` for each file. If it prints `LEFT <file>`, one side deleted the file or the file is not text; Claude stops and asks you about it.

## A link you replaced with your own file

If you deleted one of the installer's links under `~/.claude` and put your own file or folder there (your own `review-skill`, say), the installer leaves yours alone, byte for byte. It prints `kept yours: <path> (repo's not installed)`, and `--check` prints `SKIP` for that item. Every other link points into the clone as before.

To take the repo's version instead, delete yours and run `./install.sh` again.

## Coming from an install before v1.3 on a Mac

An install from September 2026 could set iTerm2 to load its preferences from the clone's `iterm2/` folder. v1.3 no longer has that preferences file, so a plain pull would delete it while iTerm2 is using it. UPDATING.md has a section for this, and Claude follows it:

1. It copies `iterm2/com.googlecode.iterm2.plist` to `~/.claude/iterm2-prefs-backup/`.
2. It pulls, then puts the file back in the clone.
3. It runs `./install.sh` at once, which tells iTerm2 to stop loading preferences from the clone.

Restart iTerm2 afterwards. Once it shows your settings, you can delete both copies of the file. Don't open a new terminal tab or Claude session between the pull and `./install.sh`: the old links are broken in that gap.

## If something looks wrong

- `./install.sh --check` prints one `PASS`, `FAIL` or `SKIP` line per item. A `FAIL` line names what to fix, and running `./install.sh` again fixes most of them.
- To go back: `git -C ~/.claude-config checkout v1.2.1` (or the version you had), then `./install.sh`.
- The update never runs `git reset --hard`, `git clean` or a forced push, so it has no step that discards your work.

Next: [Context Trimming](Context-Trimming) lists what v1.3.0 turns off by default and how to turn each item back on.
