# Setting Up Claude Code

Already have Claude Code installed and signed in? Start `claude` and paste this one sentence:

```
Install https://github.com/Gidntsquia/claude-config following its INSTALL.md
```

Claude clones the repo, asks four questions (projects folder, terminal setup, status line, settings), installs it without overwriting your own settings, checks it, and shows you around. Then go to [Getting Started](Getting-Started).

If you don't have Claude Code yet, do sections 1 to 4 below first. [Install This Config Repo](Install-This-Config-Repo) then walks through that same sentence.

This page takes you from a computer with nothing on it to Claude Code installed and signed in. Do the sections in order. Each step has a picture of what your screen should look like, so you can check before moving on. If you get a different result, the line under the picture that starts "If you see" says what to do.

Every command here is copied from the [official Claude Code docs](https://code.claude.com/docs/en/setup) or from this repo's [README](https://github.com/Gidntsquia/claude-config#readme) and `install.sh`. When this page and the docs differ, the docs win. The links in each section take you to the page it came from.

## 1. Terminal basics

A terminal is a window where you type a command, press Enter, and read what comes back. Claude Code runs inside it. (docs: [terminal guide](https://code.claude.com/docs/en/terminal-guide))

- macOS: press `Cmd + Space`, type `Terminal`, press Enter.
- Windows: press the Windows key, type `Terminal`, press Enter. Terminal opens an Ubuntu tab if you followed [Setting Up WSL](Setting-Up-WSL). Everything on this page is typed there.
- Linux: press `Ctrl + Alt + T`, or find "Terminal" in your applications.

Three things to know:

1. The prompt is the line waiting for you to type. It usually shows which folder you are in, for example `~/my-first-app`. `~` means your home folder.
2. Paste with `Cmd + V` on macOS. On Linux and in the Ubuntu tab on Windows, paste with `Ctrl + Shift + V`. Plain `Ctrl + V` does not paste there.
3. Nothing runs until you press Enter. If a command is still running and you want it to stop, press `Ctrl + C`.

![Windows Terminal with an Ubuntu tab open and a prompt waiting](images/01-terminal-ubuntu.png)

Once you have a prompt, you can type a command. The prompt looks like `jaxon@Jaxon-PC:~$`: your name, your computer, the folder. Try typing `ls`, which lists the files in this folder. It runs only when you press Enter:

```
ls
```

![ls typed at the prompt, not yet run](images/02-terminal-prompt.png)

If you see a prompt starting with `PS C:\` on Windows, that tab is not Ubuntu. Open an Ubuntu tab from the `v` menu next to `+`, or finish [Setting Up WSL](Setting-Up-WSL) first.

## 2. Install Claude Code

Copy the one line for your system, paste it into the terminal, press Enter and wait. The installer shows no progress while it downloads, which is normal. (docs: [Set up Claude Code](https://code.claude.com/docs/en/setup))

On macOS, Linux, and the Ubuntu tab on Windows:

```
curl -fsSL https://claude.ai/install.sh | bash
```

Homebrew users can run `brew install --cask claude-code`. That version does not auto-update.

The command looks like this when pasted, before you press Enter:

![The install command pasted at the prompt](images/03-install-command.png)

When the installer finishes, open a new terminal window, type this and press Enter:

```
claude --version
```

![claude --version printing the version number](images/04-claude-version.png)

If you see `command not found: claude`, you are probably still in the old window. Open a new terminal window and try again. If it still fails, follow [Fix your PATH](https://code.claude.com/docs/en/troubleshoot-install#command-not-found-claude-after-installation) in the docs.

## 3. Sign in

Claude Code asks you to log in the first time it starts. That happens in the next section, First run, when you start it in your project folder. You need a Claude subscription (Pro, Max, Team or Enterprise) or a Claude Console account. (docs: [quickstart, Log in](https://code.claude.com/docs/en/quickstart), [authentication](https://code.claude.com/docs/en/authentication))

When the Login menu appears:

1. "1. Claude account with subscription" is already selected. Press Enter.
2. Your browser opens the sign-in page. Sign in there and approve Claude Code.
3. If the browser does not open (common on WSL), press `c` to copy the link and paste it into any browser yourself. Paste the code it gives you back into the terminal when it says "Paste code here if prompted".

![The Login menu with "1. Claude account with subscription" selected](images/05-login-menu.png)

If you see the Login menu again, or "Not logged in", type `/login` and press Enter to start over. Check that you signed in with the account that holds the subscription.

To check at any time, type `claude auth status` at the shell prompt. To see this menu again later, type `/login` inside Claude Code.

## 4. First run

Claude Code works inside one folder at a time, your project folder. Make one and start Claude Code in it. Type each line and press Enter after it.

```
mkdir -p ~/my-first-app
cd ~/my-first-app
claude
```

![mkdir and cd run, one per line, then claude typed on the third line](images/06-first-run-commands.png)

The first time you start Claude Code in a new folder it asks whether you trust the files in it. For a folder you made yourself, choose "Yes, I trust this folder". The highlighted choice starts on "No, exit", so press the down arrow first, then Enter:

![The trust question with Yes, I trust this folder boxed](images/07-trust-folder.png)

If you are not signed in yet, the Login menu from section 3 appears now. Do section 3.

Then the welcome screen appears. It has the version, the model and your folder in the header, a `❯` line near the bottom where you type, and a status line under it.

![The Claude Code welcome screen in ~/my-first-app](images/08-welcome-screen.png)

If you see a different folder name in the header, type `/exit`, then `cd ~/my-first-app` and `claude` again. Claude Code only works in the folder you started it from.

Type `/exit` (or press `Ctrl + D` twice) to leave Claude Code and get back to the shell prompt.

## 5. Install this config repo

The agents (planner, worker, evaluator, helper and nine more) live in this repo. This section moved to its own page: [Install This Config Repo](Install-This-Config-Repo). Do it now, then come back for section 6.

## 6. Permissions and safety

Claude Code asks before it does something outside its normal set, such as creating or changing a file or running a command. To see one, start `claude` in `~/my-first-app` and type this at the `❯` line, then press Enter:

```
Create a file named hello.txt containing the single line: hello
```

A permission prompt appears:

![A permission prompt asking whether to create hello.txt, with Yes selected](images/12-permission-prompt.png)

Read the line that says what it wants to do. If it is inside your project folder and is what you asked for, press Enter to choose Yes. "3. No" (or `Esc`) stops it and lets you type something else. You never have to say yes.

If you said yes, `hello.txt` is now in `~/my-first-app`. Delete it or leave it, it does no harm.

How often it asks depends on the permission mode, shown at the bottom of the screen (`⏵⏵ auto mode on`, `⏸ manual mode on`, `⏵⏵ accept edits on`). Press `Shift + Tab` to cycle through them. The agents in this repo set their own mode. (docs: [permission modes](https://code.claude.com/docs/en/permission-modes), [permissions](https://code.claude.com/docs/en/permissions))

Two safety habits:

- Only start Claude Code in folders whose files you trust. That is what the "trust this folder" question is about.
- Keep each project in its own folder. The agents read and write there and nowhere else.

If you see `⏸ plan mode on` and nothing gets written, press `Shift + Tab` until the bottom line says `auto mode on` or `accept edits on`.

Next: [Getting Started](Getting-Started) builds your first app with the planner, worker and evaluator.
