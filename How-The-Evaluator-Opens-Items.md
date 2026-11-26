# How the Evaluator Opens Items

The [Workflow](Workflow) page says what the evaluator does. This page has the detail of how it opens each item on the desktop: nothing on screen first, shown when its question is up. The evaluator runs the same commands on a Windows PC (WSL) and on a Mac. `install.sh` links the tools for the computer it runs on: `local-tools/common/` everywhere, plus `local-tools/wsl/` or `local-tools/macos/`.

## Nothing shows before its question

Every item is opened through `win-app.sh --hidden`, or `term-open.sh` for a terminal.

### On Windows (WSL)

A WinEvent hook catches the new window at creation and moves it off-screen with no taskbar button before its first paint. `win.sh show` brings it on screen only when the question is up. After you answer the readiness question, `evshow.sh` brings the first item on screen and its question follows within a few seconds.

`flash-test.sh <firefox|wt> 20` launches an app 20 times under a ~35 fps screen capture and counts frames in which anything flashed. Measured 2026-10-29:

- firefox: `frames: 0 over 20 launches, max hide 16 ms`
- wt: `frames: 0 over 20 launches, max hide 16 ms`

So no app needed the fallback of opening as a tab in your own window. The tool also prints "taskbar frames" for wt. Those are the active-button highlight of whatever window had focus as it fades. No new button appears.

### On a Mac

The openers only write the item down. They print `hidden: <id> 0 0 <title> (deferred)` or `opened <Title> id=<id> (deferred)` and open nothing, so there is nothing to hide. The item is opened at its show, inside the terminal you already have. Your iTerm2 window is never moved or resized, so it can stay full screen, and no Firefox or Safari is started.

A file or terminal item is shown in one of three ways, and the show line ends in the one used: `shown: <id> <title> mode=<mode>`.

| Mode | What you see | How it is opened | How it is closed |
|---|---|---|---|
| `tmux` | A tmux pane on the right half of the evaluator's pane | `tmux split-window -h -d`, 50% | `tmux kill-pane` on its pane id |
| `iterm` | An iTerm2 split pane on the right of the session | iTerm2 `split vertically` of the session whose tty is tmux's `#{client_tty}` | The item's process is ended and that one session closed |
| `tab` | A new iTerm2 tab, left selected | iTerm2 `create tab` in the same window | The same as `iterm` |

- A terminal item runs `env -u TMUX tmux attach -t <Title>`. A file page shows its source file in `less -R`, opened at the first line of the range you were sent (`q` is not needed: the evaluator closes it).
- The modes rotate inside one run: the first file or terminal item uses `tmux`, the second `iterm`, the third `tab`, then `tmux` again. When a run used more than one, the evaluator's last question asks which you want to keep. `EVSHOW_MAC_MODE=tmux|iterm|tab` in the environment fixes one mode for the run.
- A web page (`http(s)` URL or `.html` file) is handed to `open`, so it lands in your default browser: `shown: <id> <title> mode=browser`. The tools never script or close it; the page is yours to close. Web items do not count in the rotation.
- If iTerm2 is not installed or not running, or `osascript` errors or stays silent for 10 seconds, the show prints `mode <mode> failed: <its text>` and shows the item in `tmux` mode. If tmux fails too the line is `not shown: tmux: <its text>`, exit 1.
- The item before closes at each show. `evshow.sh end` closes the open item and prints `now unchanged`: the terminal was never moved, so there is nothing to put back.
- No picture is taken: `evshow.sh path shown` prints `no picture (macOS)`. The proof is the `shown:` line and your answer.
- `evshow.sh noflash` prints `no-flash: not measured (macOS)`: nothing exists before its show, so there is nothing to time.

In `tab` mode the new tab covers the evaluator's tab. Look at the item, then switch back (Cmd+Shift+[) to answer.

The Mac tools use bash 3.2, `tmux`, `osascript` and `python3` only. They need no Accessibility or Screen Recording permission. The first `iterm` or `tab` show may make macOS ask once whether your terminal may control iTerm2; answer Allow. Without iTerm2 (`./install.sh --check` prints `WARN iTerm2 not installed: tmux pane mode only`) every item is a tmux pane.

Measured on this Mac, 2026-11-26, iTerm2 3.7 full screen: an iTerm2 split was up 0.6 to 1.4 s after the show started.

## Files are shown as pages in Firefox

VS Code is never opened. A `.md`, log, text or source file is turned into one self-contained HTML page by `file-page.sh "<path>" [A-B]` and opened in Firefox like any other item. On a Mac the same commands run, but the show opens the page's source file in `less -R` inside the terminal (see On a Mac above), so a `.md` is read as its text.

- A `.md` is rendered: headings, lists, tables, code blocks, links and images. Relative links and images resolve against the file's folder.
- Any other file is plain monospace text with line numbers. `A-B` shows only those lines under their real numbers.
- Every page starts with the file's absolute path and its modified time in ET.
- A file over 2 MB shows its last 5,000 lines under `showing last 5000 of <N> lines`.

The helper prints one of two lines:

- `page: <html path>|<title>` means the page was written under the session's state dir. The title is `<file name> fp-<6 random characters>`, and the evaluator opens it with `win-app.sh --hidden --title "<title>" firefox "<html path>"`.
- `not built: <reason>` (exit 1) means nothing was written.

The page is a snapshot, built anew for every open. A `.md` that exists on GitHub still opens as its GitHub URL.

## When an item does not open

Every failed open prints one line that names its cause, and the evaluator retries twice with a fresh title. If the third open fails too it opens nothing else. It quotes the line in that item's question together with the item's path or URL, and goes on to the next item. While a full-screen game runs it retries nothing and gives you the path with the game line.

| Line | Exit | Meaning |
|---|---|---|
| `not hidden: title not loaded within Ns (want '<t>'; hidden N window(s): ...)` | 1 | The page did not load under that title. |
| `not opened: VS Code is retired; use file-page.sh "<path>"` | 2 | `win-app.sh code ...` in any mode. VS Code is never started, and the file is shown as a file page in Firefox. |
| `not built: <reason>` | 1 | `file-page.sh` could not build the page (missing, a folder, unreadable, binary, bad line range). The evaluator quotes the line and gives the file's path in its question. |
| `not hidden: <App> dialog: <its text>` | 1 | The app answered with a dialog. It is closed, never shown. |
| `not <verb>: error: <message>` | 1 | A PowerShell error inside `winctl.ps1`. |
| `not shown: blank window <HWND>` | 1 | The window holds no item (its title is only the app's name). |
| `not shown: window <HWND> covered by ...` / `not topmost` (`...; hidden again`) | 1 | The window is not the top one at its place. It is taken off the screen again and nothing stays visible. |
| `not shown: window <HWND> would overlap terminal <HWND> (...); it stays hidden` | 1 | The terminal lies over the item's place and could not be moved. `evshow.sh` moves a maximized terminal to its place first. |
| `not shown: window <HWND> opened as '<title>' now shows '<other title>' (another page was opened in it)` | 1 | A link clicked elsewhere loaded into the hidden window. The window is left alone and the item is reopened. |
| `not shown: show started <time> did not finish within 100s (Windows did not run the helper)` | 1 | `evshow.sh wait` waited for a show that had started. Before this line it prints `wait: show started <time> is still running after 8s ...` and keeps waiting, so a slow start is not reopened as a second window. |
| `mode <mode> failed: <its text>` | 0 | Mac. iTerm2 is missing or not running, or `osascript` refused or did not answer within 10 s (for example the Automation prompt was left open). The item is then shown as a tmux pane, and the `shown:` line follows. |
| `not shown: tmux: <its text>` | 1 | Mac. The tmux pane could not be opened either, for example the evaluator is not running inside tmux. |
| `not opened: <its text>` | 1 | Mac, `term-open.sh`. tmux could not make the item's session. |
| `not captured: ...` | 1 | Mac, `screen-capture.sh`. A picture needs the Screen Recording permission, which the tools do not ask for. The `shown:` line and your answer are the proof. |
| `refused: window <id> was not opened by this session` | 1 | A window id the session never gave out. The window is left alone. |
| `not found: N windows hold '<title>': HWND\|cloaked\|title; ...` | 1 | `win.sh find` found 0 or 2+ windows, or `win.sh me` found none. Of 2+ terminals holding its marker, `me` takes the foreground one, else the topmost, and adds `me: took <HWND> of <N>`. |
| `not hidden: a full-screen game is running` | 3 | The game guard. Also written to `~/.cache/claude-config/game-deferred.log`. |

## Proving the openers

On a Mac, `test/evaluator-tools.sh --live` (run it in tmux inside iTerm2) runs a whole three-item evaluation with the installed tools: a file as a tmux pane, a terminal item as an iTerm2 split, a file as an iTerm2 tab, each shown after a written answer and closed at the next. It checks that the window's bounds did not change. It opens those three in your terminal for a few seconds each. Without `--live` the same script checks the tools against a stand-in `tmux`, `osascript` and `open` and opens nothing; CI runs that form.

On Windows, `open-streak.sh [n=10] [firefox|page]` tests the openers. For each app it does this n times:

1. It opens a token file hidden. `page` builds a token `.md` through `file-page.sh` first and opens that page in Firefox.
2. It shows the window at `1030 0 1530 1400`.
3. It checks place, title, cloak state and that the content area is painted.
4. It closes the window.

It prints one line per open: `open 3 firefox: shown <HWND> 1030 0 1530 1400 title-ok cloaked=0 nonblank 41.2%` or `open 3 firefox: FAIL <stage>: <reason>`. The last line is `streak: firefox 10/10 shown, page 10/10 shown`, and the exit code is 0 only at n/n.

Each window is on screen, on top, for a few seconds at the right of the display, so run it while you are not using that part of the screen. A window you minimize or cover fails stage `show`, and says so. The test windows let mouse clicks through to the window underneath, so the test can run while you use the screen.

## What EVAL.md records about the opens

`plans/EVAL.md` quotes four lines per item and one for the whole eval.

- The `hidden:` line says how long the window could have been visible before it was hidden. 0 ms means never. On a Mac it ends in `(deferred)`: the window did not exist yet.
- The `shown:` line says where the item was put: its place on screen, or on a Mac `mode=tmux`, `mode=iterm`, `mode=tab` or `mode=browser`.
- `elapsed` says how long the item took to show after your answer.
- `no-flash: PASS` says no window came on screen before its question. On a Mac the line is `no-flash: not measured (macOS)`.

Back to [Workflow](Workflow).
