# Iwera plugin for Claude Code

Iwera (https://iwera.com) is a free website where you describe the app you want and build it step by step with your own Claude Code. This plugin connects Claude Code on your computer to your project on Iwera: Claude Code reads your instructions, tasks and decisions from the project page, builds the app in a folder on your computer and reports progress back to the page.

Version: **0.2.5**
SHA-256 of `plugin/bin/iwera`: `332a49b67d14376aaa57f9351972bfb75f0fdebd8fe3757affecf8abc777fbcd`

## Requirements

- macOS with the Terminal app, or Windows 11 with Git for Windows installed (https://git-scm.com/install/windows; it adds Git Bash, git and curl). Windows 10 and Linux are not tested yet.
- Claude Code 2.1.347 or later, running in a terminal (check with `claude --version`).
- `curl` (already on macOS, comes with Git for Windows).

Windows is supported from version 0.2.1. Claude Code runs the plugin's commands in Git Bash, so install Git for Windows first and then start a new Claude Code session. A pre-release build of 0.2.1 was tested on Windows 11 Home with Git for Windows 2.56.1 and Claude Code 2.1.347: connecting, listening, chat, the feature map, decision tiles, tasks, the local preview and disconnecting all worked. On Windows the plugin listens for new instructions with a fallback loop, not with the watcher (see "Known limits on Windows" below). You can also run Claude Code inside WSL on Windows; there the plugin works as on Linux, which is not tested yet.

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

To stay on exactly this release, add the marketplace with the release tag: `/plugin marketplace add iweracom/iwera#v0.2.5`

When you install, Claude Code warns that plugins can run code on your computer, with access to your files and shell. That is true for this plugin too: read below what it runs and sends.

## Check that you have the same program

In a Claude Code session where the plugin is enabled, ask Claude Code to run `iwera version` (the old name `iwera wersja` also works). It prints two lines: the version and the SHA-256 checksum of the program file. Both must match the version and checksum at the top of this page. A different checksum means the program was changed: do not connect it to your project and write to contact@iwera.com.

## Updates

Claude Code does not update plugins from marketplaces outside Anthropic by itself (automatic updates are off by default). To update:

- In Claude Code: type `/plugin`, open **Installed**, choose **iwera** and **Update now**.
- From the shell: `claude plugin update iwera@iwera`

You can turn on automatic updates for this marketplace in `/plugin` > **Marketplaces** > **iwera**.

The plugin has a fixed version number, so you get a new release only when we publish a new version, not with every change in this repository.

If the program says "Update the Iwera plugin: the server no longer accepts this connector version", the Iwera server needs a newer plugin. The server saved nothing. Update as above, then ask Claude Code to run `iwera version` to check the version. A new connection code does not help.

If the program says "Iwera needs the project owner to accept the current Terms of Service", the Iwera Terms have changed and the owner of the project has not accepted the new version yet. This is not a network problem and the key stays on your computer. Open https://iwera.com, sign in and accept the Terms. The watcher keeps checking every 30 seconds and listens again by itself; other commands work again on the next try. Available from version 0.2.4; older versions showed "no connection" here.

If the connection breaks for a moment, the program retries by itself (from version 0.2.5): reads up to two more times within about 28 seconds, writes only when the request surely did not reach the server. If a write breaks half way, or the server answers it with an error such as 502, the program does not repeat it: it says that it is not known whether the changes arrived, and Claude Code checks what is saved before it sends anything again. The message about an insecure connection appears only for a real certificate problem.

## Approvals in Claude Code

Claude Code asks before it runs a command. The window has three choices: "Yes", "Yes, and don't ask again for: <prefix> \*" and "No".

- "Yes" allows this one command.
- "Yes, and don't ask again" saves a permanent rule for this project (in `.claude/settings.local.json` at the root of the git repository) for every command that starts with the prefix shown in the window. The rule also works in later sessions.
- Read the prefix in the window before you choose. It may be narrow (for example `iwera write *`) or broad (`iwera *`), and a broad one also covers connecting and switching projects.
- Never choose "don't ask again" when connecting the computer to a project (`iwera connect`, also with `--confirm` or `--replace`; old name `iwera polacz`, also with `--potwierdz` or `--zamien`), nor when disconnecting (`iwera disconnect` or the old `iwera odlacz`, because the same rule would also cover `--all`, which disconnects every project on the computer), and never for the prefix `iwera *`. Answer "Yes" each time instead.

Commands of the plugin's own program `iwera` (from `plugin/bin`). Since version 0.2.1 the names are English; the old Polish names in brackets still work the same way, so nothing stops working after an update:

- `iwera connect CODE`, `iwera connect --confirm`, `iwera connect --cancel`, `iwera connect CODE --replace` (`polacz`, `--potwierdz`, `--anuluj`, `--zamien`): connect this folder to a project.
- `iwera start --model "<name>"`: tell the page that this conversation is listening.
- `iwera inbox`, `iwera read <collection> [id]` (`skrzynka`, `czytaj`): read instructions, tasks and decisions from the project.
- `iwera write <file.json>`, `iwera map <file.json>` (`zapisz`, `mapa`): send replies, task progress, decision tiles and the feature map.
- `iwera issued <id>`, `iwera status`, `iwera wait` (`wystawiony`, `stan`, `czekaj`): local checks and the fallback way of listening.
- `iwera disconnect` (`odlacz`; options `--project <id>` and `--all`, old `--projekt` and `--wszystko`): disconnect.
- `iwera version` (`wersja`): version and checksum (no network).

The plugin's skills in Claude Code are `/iwera:start` (connect or resume) and `/iwera:disconnect`; Claude Code also uses the skills build, map, preview and approvals by itself. Before 0.2.1 the disconnect skill was called `/iwera:odlacz`.

These are not the only commands. The plugin's instructions also tell Claude Code to build your app in its folder and run it only on 127.0.0.1: for example it checks the port with `lsof` (on Windows with `Get-NetTCPConnection` in PowerShell, called from Git Bash), checks the preview with `curl` to 127.0.0.1, starts the app server in the background (for example `npx --no expo start`, or `python3 -m http.server` bound to 127.0.0.1; on Windows `python` or `py -3` if that is the name of Python 3) and makes temporary files with `mktemp`. A phone simulator or emulator starts only when you ask for it or agree. New packages are installed only after your "yes" in Claude Code, where possible without install scripts; for a new Expo app the instructions suggest the commands to you (for example `npx create-expo-app`, `npx expo install`, `npm install --ignore-scripts`) and you run them yourself. The instructions also tell Claude Code to use `git` in your app folder: `git init` when there is no repository yet, a separate branch for each task, commits, and a merge into the main branch only after you approve the result on your project page. They tell it not to run `git push` unless an approved step names it, and even then only after your "yes" in Claude Code. Each of these commands also goes through the approval window, so read it before you choose.

## What the plugin sends and where

The program talks only to the fixed address written in it: `https://ukcfuzcxnrwglcykboen.supabase.co/functions/v1/api` (the Iwera service, over HTTPS with certificate checks and no redirects). For Iwera running on your own computer it uses only `http://127.0.0.1` with a port from 5350 to 5399. It does not take other addresses from files, settings or server answers.

From version 0.2.5 the program ignores the environment variables `CURL_CA_BUNDLE`, `SSL_CERT_FILE`, `SSL_CERT_DIR` and `SSLKEYLOGFILE`, so a folder or a script cannot make it trust another certificate or save the connection secrets. The downside: on a company network that replaces certificates with its own, the plugin may not connect.

What it sends:

- When connecting: the one-time code from your project page and a checksum of a new key. The key itself is created on your computer and saved only in `~/.iwera`. After you confirm, the key goes with each request in a header. To the Iwera service on the internet it always travels over the encrypted connection (HTTPS).
- When starting: the name of the Claude model and a random session id.
- What Claude Code writes for the project page: chat replies, task status and progress notes, decision tiles (plans and results), the feature map of your app and the local preview address (`http://127.0.0.1:<port>`). The content always goes from a file, never from command arguments. The plugin's instructions tell Claude Code never to send code, `.env` files, keys, passwords or tokens.
- With every request: the plugin version and a session id while listening. Requests to the Iwera service on the internet also carry its public key (it is public by design).

What it saves on your computer: in `~/.iwera` (on a Mac readable only by you; on Windows it is the `.iwera` folder in `C:\Users\<name>`, protected by the permissions of your user profile) the keys, the list of connected folders, session ids, which project each Claude Code conversation listens to, the ids of decision tiles this computer created, and a list of every folder this computer has ever connected (`~/.iwera/znane`, kept even after `iwera disconnect --all`, so that you can connect such a folder again later, while an `.iwera.json` this computer did not write is still refused). In the app folder it saves `.iwera.json` (the server address, the project id and the language, no secrets).

## The watcher

The plugin has one background watcher (`plugin/monitors/monitors.json`). It starts when you run `/iwera:start` and runs `iwera watch`: at regular intervals (from 2 seconds to 2 minutes, as the server sets) it asks the Iwera service whether there is something new for this project. It prints only fixed lines, such as "IWERA: new instructions (2). Run: iwera inbox". Claude Code receives these lines as notifications, so they reach Claude. The watcher runs with your user's permissions, outside the sandbox, like any program you start yourself. On Windows the watcher stops at once and the fallback loop listens instead (see below).

## Known limits on Windows

- The plugin tells Claude Code conversations apart by the Claude Code process number (`CLAUDE_PID`, which Claude Code sets). If two conversations at once get mixed up, use one conversation with Iwera at a time.
- On Windows the watcher does not listen. In the test on Windows 11 it never reported in, so from 0.2.1 it stops at once on Windows (with the line "IWERA: on Windows the watcher does not listen; the fallback loop does…", which you may or may not see). Instead, right after `iwera start` the plugin's instructions tell Claude Code to start the fallback loop (`until iwera wait; do :; done`) in the background through the Bash tool. When a new instruction arrives, the loop ends with one fixed line; Claude Code reads the inbox and starts the loop again before it works on the instruction. In the test, a message from the page reached Claude Code within about 12 seconds.
- `iwera status` on Windows shows `czujka=nie` (watcher off) as normal; `petla=dziala` means the fallback loop is listening.

## Disconnect and uninstall

- Disconnect this folder: in Claude Code type `/iwera:disconnect` (or ask Claude Code to run `iwera disconnect`). The key is revoked on the server and deleted from the computer when no other folder of this project uses it.
- Disconnect all projects on this computer: `iwera disconnect --all`.
- Disconnect one project when its folder is gone: `iwera disconnect --project <project id>`.
- You can also disconnect a computer on the Iwera project page.
- Uninstall the plugin: in Claude Code type `/plugin`, open **Installed**, choose **iwera** and remove it. After uninstalling you can delete the `~/.iwera` folder, which also removes the list of folders in `~/.iwera/znane`. The code of your app stays in its folder.

## Security

Report security problems to contact@iwera.com. See [SECURITY.md](SECURITY.md).

## Licence

Copyright (c) 2026 Q87 sp. z o.o. All rights reserved. This plugin is proprietary software, not open source. You may install and use it, free of charge, only to connect Claude Code to the Iwera service (https://iwera.com), in line with the Iwera Terms of Service (https://iwera.com/terms/). Without written permission from Q87 sp. z o.o. you may not copy it beyond what installing and using it requires, modify, distribute or sublicense it, or use it with other services. It comes "as is", without warranty. The full text is in [LICENSE](LICENSE); the same file is installed with the plugin as `plugin/LICENSE`. Questions: contact@iwera.com.

Iwera is not affiliated with, endorsed by or sponsored by Anthropic, Apple, Google or GitHub. Claude and Claude Code are trademarks of Anthropic, PBC. Apple, iPhone, Mac, Xcode and App Store are trademarks of Apple Inc. Google, Android and Google Play are trademarks of Google LLC. GitHub is a trademark of GitHub, Inc.
