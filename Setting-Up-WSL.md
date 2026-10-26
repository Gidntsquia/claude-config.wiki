# Setting Up WSL (Windows only)

On a Mac or Linux? Skip this page and go to [Setting Up Claude Code](Setting-Up-Claude-Code).

**The short way:** once this page gives you an Ubuntu tab and [Setting Up Claude Code](Setting-Up-Claude-Code) sections 2 to 4 give you a signed-in `claude`, the rest is one sentence. Start `claude` in the Ubuntu tab and paste:

```
Install https://github.com/Gidntsquia/claude-config following its INSTALL.md
```

Say yes to the terminal setup and new Windows Terminal tabs open Ubuntu with tmux and 4 Claude panes in your projects folder. Without WSL, the same sentence in Git Bash installs the agents, skills and settings, and says it skipped the status line and the tmux setup, which need WSL.

> **Manual install.** The sections below are the by-hand steps for WSL itself; the config repo's manual steps are in [Setting Up Claude Code, section 5](Setting-Up-Claude-Code#5-install-this-config-repo).

Claude Code on Windows runs best inside **WSL** (Windows Subsystem for Linux): a real Ubuntu Linux that lives inside Windows and opens as a tab in Windows Terminal. This page gets you from plain Windows to an Ubuntu tab you can type in. Do the sections in order. Each step has a picture of what your screen should look like; if you get something different, the **If instead you see** line says what to do.

Every command here is copied from the official docs, linked at the section that uses it. When this page and the docs differ, the docs win. If something goes wrong that this page does not cover, see the [WSL troubleshooting page](https://learn.microsoft.com/windows/wsl/troubleshooting).

## 0. Windows 10 or Windows 11

WSL needs **Windows 11**, or **Windows 10 version 2004 or newer (Build 19041 or newer)**. (docs: [Install WSL, prerequisites](https://learn.microsoft.com/windows/wsl/install#prerequisites))

To check which one you have: press **Windows logo key + R**, type **winver**, select **OK**. The window that opens shows the version and build. (docs: [Manual install, check your version](https://learn.microsoft.com/windows/wsl/install-manual))

```
winver
```

- **Windows 11:** Windows Terminal is already installed. Go on to section 1.
- **Windows 10:** install **Windows Terminal** from the Microsoft Store first ([Install Windows Terminal](https://aka.ms/terminal)), then go on to section 1. (docs: [Windows Terminal install](https://learn.microsoft.com/windows/terminal/install))

If your build is lower than 19041, run Windows Update first; this page will not work until it is done.

## 1. Turn on WSL and install Ubuntu

(docs: [Install WSL](https://learn.microsoft.com/windows/wsl/install))

1. Press the Windows key and type `Terminal`. **Right-click** Terminal and choose **Run as administrator**. Say **Yes** when Windows asks. A PowerShell tab opens; its prompt starts with `PS C:\`.
2. Type this and press Enter:

```
wsl --install
```

It turns on WSL, then downloads and installs Ubuntu (the default). You will see lines like `Downloading: Ubuntu` and `Installing: Ubuntu`. It takes a few minutes.

![PowerShell after wsl --install: Downloading Ubuntu, then Installing Ubuntu](images/w1-wsl-install.png)

3. When it says the changes take effect after a reboot (or the prompt comes back), **restart your computer**. This is the only time you need PowerShell; from here on you type in Ubuntu.

The first-time "turn on WSL" messages and the restart are not pictured: they happen once per computer and this guide's test PC already had WSL turned on.

**If instead you see** `0x80370102` (or `0x80070003`), or a message about virtualization: turn on **virtualization** in your computer's BIOS (usually under the CPU options; search the web for your PC model plus "enable virtualization"), restart, and run `wsl --install` again. (docs: [troubleshooting, installation issues](https://learn.microsoft.com/windows/wsl/troubleshooting#installation-issues))

**If instead you see** the WSL help text, or a message that WSL or the distribution is already installed (for example `ERROR_ALREADY_EXISTS`): WSL itself is already on, so install Ubuntu by name instead. The docs write this as `wsl --install -d <DistroName>`; for Ubuntu, `<DistroName>` is `Ubuntu`:

```
wsl --install -d Ubuntu
```

(docs: [Install WSL](https://learn.microsoft.com/windows/wsl/install#install-wsl-command), the note under the command)

## 2. Create your Linux user

(docs: [Set up your Linux username and password](https://learn.microsoft.com/windows/wsl/setup/environment#set-up-your-linux-username-and-password))

After the restart, Ubuntu opens by itself (if it does not, press the Windows key, type `Ubuntu`, press Enter). The first start takes a minute, then it asks you to create a user:

1. **User name:** type a short name in **lowercase**, with no spaces (for example `jaxon`), and press Enter. If it already shows a suggested name, pressing Enter accepts it. This name has nothing to do with your Windows name or password.
2. **Password:** type a password and press Enter, then type it again and press Enter. **Nothing shows while you type the password**, not even dots. That is normal. Remember it: Ubuntu asks for it whenever you install something.

![Ubuntu's first start asking for a user name](images/w2-create-user.png)

Then Ubuntu prints a welcome message and your **prompt**: your user name, `@`, your computer's name, a colon, the folder you are in, and `$`. The folder is `~` (your Linux home folder) when you open Ubuntu from the Start menu or Terminal; it can show a Windows folder like `/mnt/c/Users/<you>` when Ubuntu starts from somewhere else. Either way, the `$` at the end means it is waiting for you.

![The welcome message, then the prompt jaxon@Jaxon-PC ending in $](images/w3-first-prompt.png)

**If instead you see** the window close at once, or `Windows Subsystem for Linux has no installed distributions`: restart your computer, then press the Windows key, type `Ubuntu` and press Enter to open it from the Start menu. If it still fails, run `wsl --install -d Ubuntu` in an administrator PowerShell, as in section 1. (docs: [troubleshooting, installation issues](https://learn.microsoft.com/windows/wsl/troubleshooting#installation-issues))

## 3. Windows Terminal

(docs: [Windows Terminal install and first tab](https://learn.microsoft.com/windows/terminal/install), [Startup settings](https://learn.microsoft.com/windows/terminal/customize-settings/startup))

Windows Terminal is the window you will type in from now on. On Windows 10 install it from the Microsoft Store ([Install Windows Terminal](https://aka.ms/terminal)) if you did not in section 0.

**Open an Ubuntu tab:** open Terminal (Windows key, type `Terminal`, Enter; no need for administrator any more). Select the **˅** (arrow) next to the **+** button at the top, and pick **Ubuntu**.

![The menu under the arrow next to +, with Ubuntu boxed](images/w4-terminal-menu.png)

**Make Ubuntu the default,** so every new Terminal window opens straight into Ubuntu:

1. In that same ˅ menu, pick **Settings**.
2. Select **Startup** on the left, and set **Default profile** to **Ubuntu**.
3. Select **Save** at the bottom right.

![Terminal Settings, Startup page, with Default profile set to Ubuntu](images/w5-default-profile.png)

Close Terminal and open it again: the tab now says Ubuntu and shows your `$` prompt.

**If instead you see** no Ubuntu in the ˅ menu: close every Terminal window and open Terminal again; it adds Ubuntu after the first start in section 2. If it is still missing, open Ubuntu once from the Start menu, then reopen Terminal.

## 4. Update Ubuntu and install the basics

(docs: [Ubuntu: develop with Ubuntu on WSL](https://ubuntu.com/wsl/docs/latest/tutorials/develop-with-ubuntu-wsl/), [Microsoft: get started with Git on WSL](https://learn.microsoft.com/windows/wsl/tutorials/wsl-git))

In your Ubuntu tab, update everything. Type this and press Enter:

```
sudo apt update && sudo apt upgrade -y
```

`sudo` asks for **the Linux password from section 2** (again, nothing shows while you type). Then it prints a lot of lines; wait until the `$` prompt comes back. The first time can take several minutes.

![sudo asking for the password after the update command](images/w6-sudo-password.png)

Then install **git** (Claude Code and this repo use it) and check it:

```
sudo apt-get install git
```

```
git --version
```

On a fresh Ubuntu, git is usually already there, so it says `git is already the newest version`; that is fine. `git --version` prints a line like `git version 2.53.0`. (`curl`, which the Claude Code installer uses, also comes with Ubuntu.)

![sudo apt-get install git saying it is already installed, then git --version](images/w7-git-version.png)

**If instead you see** `Temporary failure resolving` or other network errors: check that Windows is online, close the tab, open a new Ubuntu tab and run the update again. If you are on a work VPN, see the [troubleshooting page](https://learn.microsoft.com/windows/wsl/troubleshooting).

## 5. Where your files are

(docs: [Working across file systems](https://learn.microsoft.com/windows/wsl/filesystems), [Get started with Git on WSL](https://learn.microsoft.com/windows/wsl/tutorials/wsl-git))

- `~` is your **Linux home folder** (`/home/<your linux name>`). **Keep your projects here**, for example `~/my-first-app`. Tools run much faster on files inside Linux.
- Your Windows files are under `/mnt/c`, for example your Windows user folder is `/mnt/c/Users/<you>`. You can read them from Ubuntu, but do not keep projects there.
- To see your Linux home folder in Windows File Explorer, go home and open Explorer on it:

```
cd ~
```

```
explorer.exe .
```

(the `.` means "this folder"). Explorer opens at `\\wsl.localhost\Ubuntu\home\<you>`. Files you drop there are inside Linux.

![The Ubuntu tab after cd ~ and explorer.exe . (left) and File Explorer showing the Linux home folder (right)](images/w8-explorer.png)

**If instead you see** `explorer.exe: command not found`: you are not in an Ubuntu tab (check the tab name), or close Terminal and open a new Ubuntu tab and try again.

WSL is ready. You have an Ubuntu tab, a Linux user, git, and a home folder for your projects.

Next: [Setting Up Claude Code](Setting-Up-Claude-Code)
