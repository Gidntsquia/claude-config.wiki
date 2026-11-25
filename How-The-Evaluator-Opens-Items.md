# How the Evaluator Opens Items

The [Workflow](Workflow) page says what the evaluator does. This page has the detail of how it opens each item on the desktop: hidden first, shown when its question is up.

## Nothing shows before its question

Every item is opened through `win-app.sh --hidden`, or `term-open.sh` for a terminal. A WinEvent hook catches the new window at creation and moves it off-screen with no taskbar button before its first paint. `win.sh show` brings it on screen only when the question is up. After you answer the readiness question, `evshow.sh` brings the first item on screen and its question follows within a few seconds.

`flash-test.sh <firefox|wt> 20` launches an app 20 times under a ~35 fps screen capture and counts frames in which anything flashed. Measured 2026-10-29:

- firefox: `frames: 0 over 20 launches, max hide 16 ms`
- wt: `frames: 0 over 20 launches, max hide 16 ms`

So no app needed the fallback of opening as a tab in your own window. The tool also prints "taskbar frames" for wt. Those are the active-button highlight of whatever window had focus as it fades. No new button appears.

## Files are shown as pages in Firefox

VS Code is never opened. A `.md`, log, text or source file is turned into one self-contained HTML page by `file-page.sh "<path>" [A-B]` and opened in Firefox like any other item.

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
| `not found: N windows hold '<title>': HWND\|cloaked\|title; ...` | 1 | `win.sh find` found 0 or 2+ windows, or `win.sh me` found none. Of 2+ terminals holding its marker, `me` takes the foreground one, else the topmost, and adds `me: took <HWND> of <N>`. |
| `not hidden: a full-screen game is running` | 3 | The game guard. Also written to `~/.cache/claude-config/game-deferred.log`. |

## Proving the openers

`open-streak.sh [n=10] [firefox|page]` tests the openers. For each app it does this n times:

1. It opens a token file hidden. `page` builds a token `.md` through `file-page.sh` first and opens that page in Firefox.
2. It shows the window at `1030 0 1530 1400`.
3. It checks place, title, cloak state and that the content area is painted.
4. It closes the window.

It prints one line per open: `open 3 firefox: shown <HWND> 1030 0 1530 1400 title-ok cloaked=0 nonblank 41.2%` or `open 3 firefox: FAIL <stage>: <reason>`. The last line is `streak: firefox 10/10 shown, page 10/10 shown`, and the exit code is 0 only at n/n.

Each window is on screen, on top, for a few seconds at the right of the display, so run it while you are not using that part of the screen. A window you minimize or cover fails stage `show`, and says so. The test windows let mouse clicks through to the window underneath, so the test can run while you use the screen.

## What EVAL.md records about the opens

`plans/EVAL.md` quotes three lines per item and one for the whole eval.

- The `hidden:` line says how long the window could have been visible before it was hidden. 0 ms means never.
- `elapsed` says how long the item took to show after your answer.
- `no-flash: PASS` says no window came on screen before its question.

Back to [Workflow](Workflow).
