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

The openers only write the item down. They print `hidden: <id> 0 0 <title> (deferred)` or `opened <Title> id=<id> (deferred)` and open nothing, so there is nothing to hide. The item is opened at its show, as a page in a Firefox of its own. Your terminal is never moved, resized or split, so iTerm2 can stay full screen.

Every item is shown the same way, and the show line says so: `shown: <id> <title> mode=firefox`.

| Item | The page you see |
|---|---|
| A file | Its `file-page.sh` page: a `.md` rendered, anything else as numbered text |
| A web page (`http(s)` URL or `.html` file) | Itself |
| A terminal item | A page of what its tmux session holds at the show (`tmux capture-pane -e -p -S -`), colours kept. It is a snapshot and does not update. |

- Each show starts `/Applications/Firefox.app/Contents/MacOS/firefox -new-instance -profile <state dir>/ffprof/<id> -new-window <page>`. It is a separate Firefox on a fresh profile, so it shows no welcome page, restored session or default-browser prompt, and it has none of your tabs, logins or history.
- The item before closes first: its Firefox is killed by the pid that was recorded when it started, and its profile is deleted. A pid is killed only if its command line holds that profile's path, so your own Firefox is never signalled.
- `evshow.sh end` kills the last item's Firefox, deletes the run's profiles and prints `now unchanged`: the terminal was never moved, so there is nothing to put back.
- If Firefox.app is missing, or the Firefox it started is gone within 10 seconds, the show prints `firefox failed: <reason>`, runs `open "<page>"` and prints `shown: <id> <title> mode=browser`. That page is in your default browser and the tools never close it; it is yours to close.
- No picture is taken: `evshow.sh path shown` prints `no picture (macOS)`. The proof is the `shown:` line and your answer.
- `evshow.sh noflash` prints `no-flash: not measured (macOS)`: nothing exists before its show, so there is nothing to time.

With iTerm2 in full screen, macOS puts the Firefox window on a desktop of its own. Look at the item, then switch back to the terminal (Ctrl+Left, or a three-finger swipe) to answer.

The Mac tools use bash 3.2, `tmux`, `python3` and Firefox only. They need no Accessibility, Screen Recording or Automation permission and run no AppleScript. Without Firefox (`./install.sh --check` prints `WARN Firefox not installed: items open in the default browser, no phone pictures`) every item opens in your default browser.

Measured on this Mac, 2026-11-26, Firefox 161 beside a running Firefox: the window was on screen 1.5 to 2 s after the show started.

### Phone pictures on a Mac

`claude --agent evaluator "phone"` sends the same pictures as on the PC: 780 px wide (390 css px at 2x), a long page cut into `-p1`, `-p2`, ... parts of 780x1688 with the last one shorter. `phone-shot.sh` draws them with the installed Firefox, headless, on a scratch profile and a free port, over WebDriver BiDi with Python's standard library. No window appears, and that Firefox is killed before the tool exits. Chrome and Playwright are not used on a Mac.

If Firefox.app is missing, its port does not answer in 20 seconds or it reports an error, the tool prints `phone-shot.sh: no picture: <reason>`, exits 1 and leaves no file. The evaluator then runs the same command once more after 5 seconds. If that fails too it sends you the error line, marks the item `not shown` in EVAL.md and goes on. It never makes the picture another way.

## Files are shown as pages in Firefox

VS Code is never opened. A `.md`, log, text or source file is turned into one self-contained HTML page by `file-page.sh "<path>" [A-B]` and opened in Firefox like any other item. On a Mac the same commands run and the page opens in a Firefox of its own (see On a Mac above).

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
| `firefox failed: <reason>` | 0 | Mac. Firefox.app is missing, or the Firefox started for the item was gone within 10 s. The page is then opened with `open` in your default browser, and the `shown: ... mode=browser` line follows. |
| `not shown: open: <its text>` | 1 | Mac. `open` could not open the page either. |
| `not shown: tmux: <its text>` | 1 | Mac. The terminal item's tmux session could not be read, for example it was closed. |
| `not opened: <its text>` | 1 | Mac, `term-open.sh`. tmux could not make the item's session. |
| `not captured: ...` | 1 | Mac, `screen-capture.sh`. A picture needs the Screen Recording permission, which the tools do not ask for. The `shown:` line and your answer are the proof. |
| `refused: window <id> was not opened by this session` | 1 | A window id the session never gave out. The window is left alone. |
| `not found: N windows hold '<title>': HWND\|cloaked\|title; ...` | 1 | `win.sh find` found 0 or 2+ windows, or `win.sh me` found none. Of 2+ terminals holding its marker, `me` takes the foreground one, else the topmost, and adds `me: took <HWND> of <N>`. |
| `not hidden: a full-screen game is running` | 3 | The game guard. Also written to `~/.cache/claude-config/game-deferred.log`. |

## Proving the openers

On a Mac, `test/evaluator-tools.sh --live` runs a whole three-item evaluation with the installed tools: a file, a terminal item and a web page, each shown in a separate Firefox after a written answer and closed at the next. It checks that one Firefox of the run is alive at a time, that none and no profile is left at the end, and that your own Firefox and every iTerm2 window are as they were. It opens a Firefox window for a few seconds per item. Without `--live` the same script checks the tools against a stand-in Firefox, `tmux` and `open` and opens no window; it also makes real phone pictures with headless Firefox when Firefox.app is installed. CI runs that form.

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
- The `shown:` line says where the item was put: its place on screen, or on a Mac `mode=firefox` (`mode=browser` when Firefox could not be used).
- `elapsed` says how long the item took to show after your answer.
- `no-flash: PASS` says no window came on screen before its question. On a Mac the line is `no-flash: not measured (macOS)`.

Back to [Workflow](Workflow).
