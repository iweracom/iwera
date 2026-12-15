# Iwera plugin for Claude Code

Iwera (https://iwera.com) is a free website where you describe the app you want and build it step by step with your own Claude Code. This plugin connects Claude Code on your computer to your project on Iwera: Claude Code reads your instructions, tasks and decisions from the project page, builds the app in a folder on your computer and reports progress back to the page.

Version: **0.2.1**
SHA-256 of `plugin/bin/iwera`: `ab1747a6f6d373a24c2273159dabbfb1dcf739de8a5fd4c03736c693f0761f6f`

## Requirements

- macOS with the Terminal app, or Windows 10 or 11 with Git for Windows installed (https://git-scm.com/download/win; it adds Git Bash, git and curl; Windows support is still being tested, see below). Linux is not tested yet.
- Claude Code running in a terminal (check with `claude --version`).
- `curl` (already on macOS, comes with Git for Windows).

On Windows, Claude Code runs the plugin's commands in Git Bash, so install Git for Windows first and then start a new Claude Code session. Windows support is new in version 0.2.1 and is still being tested: it is not confirmed on a real Windows computer yet. You can also run Claude Code inside WSL on Windows; there the plugin works as on Linux, which is not tested yet.

## Install

Once per computer. In a terminal (Terminal on a Mac, PowerShell or Windows Terminal on Windows), start `claude` and type these two commands, one after the other:

```
/plugin marketplace add iweracom/iwera
```

```
/plugin install iwera@iwera
```

These are the same two commands that the "Connect" card on your Iwera project page shows. Compare them before you run them.

With a newer Claude Code (2.1.275 or later) one command does both steps:

```
/plugin install iwera --marketplace iweracom/iwera
```

From the shell instead of inside Claude Code:

```
claude plugin marketplace add iweracom/iwera
claude plugin install iwera@iwera
```

or in one step (Claude Code 2.1.292 or later): `claude plugin install iwera --marketplace iweracom/iwera`

To stay on exactly this release, add the marketplace with the release tag: `/plugin marketplace add iweracom/iwera#v0.2.1`

When you install, Claude Code warns that plugins can run code on your computer, with access to your files and shell. That is true for this plugin too: read below what it runs and sends.

## Check that you have the same program

In a Claude Code session where the plugin is enabled, ask Claude Code to run `iwera wersja`. It prints two lines: the version and the SHA-256 checksum of the program file. Both must match the version and checksum at the top of this page. A different checksum means the program was changed: do not connect it to your project and write to contact@iwera.com.

## Updates

Claude Code does not update plugins from marketplaces outside Anthropic by itself (automatic updates are off by default). To update:

- In Claude Code: type `/plugin`, open **Installed**, choose **iwera** and **Update now**.
- From the shell: `claude plugin update iwera@iwera`

You can turn on automatic updates for this marketplace in `/plugin` > **Marketplaces** > **iwera**.

The plugin has a fixed version number, so you get a new release only when we publish a new version, not with every change in this repository.

If the program says "Update the Iwera plugin: the server no longer accepts this connector version", the Iwera server needs a newer plugin. The server saved nothing. Update as above, then ask Claude Code to run `iwera wersja` to check the version. A new connection code does not help.

## Approvals in Claude Code

Claude Code asks before it runs a command. The window has three choices: "Yes", "Yes, and don't ask again for: <prefix> \*" and "No".

- "Yes" allows this one command.
- "Yes, and don't ask again" saves a permanent rule for this project (in `.claude/settings.local.json` at the root of the git repository) for every command that starts with the prefix shown in the window. The rule also works in later sessions.
- Read the prefix in the window before you choose. It may be narrow (for example `iwera zapisz *`) or broad (`iwera *`), and a broad one also covers connecting and switching projects.
- Never choose "don't ask again" when connecting the computer to a project (`iwera polacz`, also with `--potwierdz` or `--zamien`), nor when disconnecting (`iwera odlacz`, because the same rule would also cover `iwera odlacz --wszystko`), and never for the prefix `iwera *`. Answer "Yes" each time instead.

Commands of the plugin's own program `iwera` (from `plugin/bin`):

- `iwera polacz CODE`, `iwera polacz --potwierdz`, `iwera polacz --anuluj`, `iwera polacz CODE --zamien`: connect this folder to a project.
- `iwera start --model "<name>"`: tell the page that this conversation is listening.
- `iwera skrzynka`, `iwera czytaj <collection> [id]`: read instructions, tasks and decisions from the project.
- `iwera zapisz <file.json>`, `iwera mapa <file.json>`: send replies, task progress, decision tiles and the feature map.
- `iwera wystawiony <id>`, `iwera stan`, `iwera czekaj`: local checks and a fallback way of listening.
- `iwera odlacz`: disconnect.
- `iwera wersja`: version and checksum (no network).

These are not the only commands. The plugin's instructions also tell Claude Code to build your app in its folder and run it only on 127.0.0.1: for example it checks the port with `lsof` (on Windows with `Get-NetTCPConnection` in PowerShell, called from Git Bash), checks the preview with `curl` to 127.0.0.1, starts the app server in the background (for example `npx --no expo start`, or `python3 -m http.server` bound to 127.0.0.1; on Windows `python` or `py -3` if that is the name of Python 3) and makes temporary files with `mktemp`. A phone simulator or emulator starts only when you ask for it or agree. New packages are installed only after your "yes" in Claude Code, where possible without install scripts; for a new Expo app the instructions suggest the commands to you (for example `npx create-expo-app`, `npx expo install`, `npm install --ignore-scripts`) and you run them yourself. The instructions also tell Claude Code to use `git` in your app folder: `git init` when there is no repository yet, a separate branch for each task, commits, and a merge into the main branch only after you approve the result on your project page. They tell it not to run `git push` unless an approved step names it, and even then only after your "yes" in Claude Code. Each of these commands also goes through the approval window, so read it before you choose.

## What the plugin sends and where

The program talks only to the fixed address written in it: `https://ukcfuzcxnrwglcykboen.supabase.co/functions/v1/api` (the Iwera service, over HTTPS with certificate checks and no redirects). For Iwera running on your own computer it uses only `http://127.0.0.1` with a port from 5350 to 5399. It does not take other addresses from files, settings or server answers.

What it sends:

- When connecting: the one-time code from your project page and a checksum of a new key. The key itself is created on your computer and saved only in `~/.iwera`. After you confirm, the key goes with each request in a header. To the Iwera service on the internet it always travels over the encrypted connection (HTTPS).
- When starting: the name of the Claude model and a random session id.
- What Claude Code writes for the project page: chat replies, task status and progress notes, decision tiles (plans and results), the feature map of your app and the local preview address (`http://127.0.0.1:<port>`). The content always goes from a file, never from command arguments. The plugin's instructions tell Claude Code never to send code, `.env` files, keys, passwords or tokens.
- With every request: the plugin version and a session id while listening. Requests to the Iwera service on the internet also carry its public key (it is public by design).

What it saves on your computer: in `~/.iwera` (on a Mac readable only by you; on Windows it is the `.iwera` folder in `C:\Users\<name>`, protected by the permissions of your user profile) the keys, the list of connected folders, session ids, which project each Claude Code conversation listens to, the ids of decision tiles this computer created, and a list of every folder this computer has ever connected (`~/.iwera/znane`, kept even after `iwera odlacz --wszystko`, so that you can connect such a folder again later, while an `.iwera.json` this computer did not write is still refused). In the app folder it saves `.iwera.json` (the server address, the project id and the language, no secrets).

## The watcher

The plugin has one background watcher (`plugin/monitors/monitors.json`). It starts when you run `/iwera:start` and runs `iwera czuwaj`: at regular intervals (from 2 seconds to 2 minutes, as the server sets) it asks the Iwera service whether there is something new for this project. It prints only fixed lines, such as "IWERA: new instructions (2). Run: iwera skrzynka". Claude Code receives these lines as notifications, so they reach Claude. The watcher runs with your user's permissions, outside the sandbox, like any program you start yourself.

## Known limits on Windows

- The plugin tells Claude Code conversations apart by the Claude Code process number (`CLAUDE_PID`, set by Claude Code 2.1.214 or later). With an older Claude Code, all conversations on the computer share one listening session, so use one conversation with Iwera at a time. If two conversations at once get mixed up, do the same.
- Claude Code does not give the watcher its process number, so on Windows the watcher usually stops at once with one line ("IWERA: on Windows the watcher does not know this conversation's number…"). The plugin's instructions then listen with the fallback loop (`iwera czekaj`) run by Claude Code through the Bash tool, which does get `CLAUDE_PID`.

## Disconnect and uninstall

- Disconnect this folder: in Claude Code type `/iwera:odlacz` (or ask Claude Code to run `iwera odlacz`). The key is revoked on the server and deleted from the computer when no other folder of this project uses it.
- Disconnect all projects on this computer: `iwera odlacz --wszystko`.
- Disconnect one project when its folder is gone: `iwera odlacz --projekt <project id>`.
- You can also disconnect a computer on the Iwera project page.
- Uninstall the plugin: in Claude Code type `/plugin`, open **Installed**, choose **iwera** and remove it. After uninstalling you can delete the `~/.iwera` folder, which also removes the list of folders in `~/.iwera/znane`. The code of your app stays in its folder.

## Security

Report security problems to contact@iwera.com. See [SECURITY.md](SECURITY.md).

## Legal

All rights reserved by Q87 sp. z o.o. You may use the plugin under the Iwera Terms of Service (https://iwera.com/terms/).

Iwera is not affiliated with, endorsed by or sponsored by Anthropic. Claude and Claude Code are trademarks of Anthropic, PBC.
