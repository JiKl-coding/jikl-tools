# jikl-tools

Small tools by JiKl: desktop apps, scripts, mobile apps and whatever else comes along. This repository hosts their
**release packages** only. Tools that can update themselves check it for new versions.

## Tools

| Tool | What it is | Platform | Releases |
| --- | --- | --- | --- |
| [jikl-hotkeys](#jikl-hotkeys) | Local vault for your secrets: hotkeys for your windows, `jh` for your terminal | Windows | [`jikl-hotkeys/…`](https://github.com/JiKl-coding/jikl-tools/releases?q=jikl-hotkeys&expanded=true) |
| [git-tools](#git-tools) | Short git aliases for everyday branch work, with safety checks | Windows (Git Bash) | [`git-tools/…`](https://github.com/JiKl-coding/jikl-tools/releases?q=git-tools&expanded=true) |

### jikl-hotkeys

A local vault for your logins, secrets and snippets. Press a shortcut such as `Alt+F1` in your VPN client and it types
the username, presses Tab, types the password and presses Enter. In a terminal, `jh run` starts a program with the
secrets it needs. Passwords, secrets and notes are encrypted on your PC and unlocked with a master password or
Windows Hello; there is no server and no account. No administrator rights needed.

1. Download `jikl-hotkeys-<version>-win-x64.zip` from the newest `jikl-hotkeys/v…` release.
2. Right-click the zip → **Properties** → tick **Unblock** → OK (avoids SmartScreen blocks).
3. Extract it anywhere and run `jikl-hotkeys.exe`. It offers to install itself for your Windows user
   (`%LOCALAPPDATA%\jikl-tools\jikl-hotkeys\`, desktop and Start menu shortcuts, uninstall in **Settings → Apps**).

The app looks for new releases here and offers to update itself; it verifies the `.sha256` checksum before installing.
The full manual is the `README.md` inside the zip.

Only the command line, without the app: download `jh-<version>-win-x64.zip` from the same release, extract it and run
`.\jh.exe setup`, then `jh vault init`.

**AI agents:** the skill [jikl-hotkeys](jikl-hotkeys/skills/jikl-hotkeys/SKILL.md) teaches an agent (Claude Code, GitHub
Copilot, Codex, Cursor…) to use your secrets through `jh` without reading them. To add it to your repository, give the
agent this prompt (the app has it under settings → command line, and `jh help skill` prints it):

```text
Add the jikl-hotkeys skill to this repository. It teaches you to use the secrets in my local vault through jh without reading them.
1. Check that `jh --version` works. If not, try "%LOCALAPPDATA%\jikl-tools\jikl-hotkeys\jh.exe" (a terminal opened before the installation does not know jh yet).
2. If jh is not installed, stop and ask me to install it from https://github.com/JiKl-coding/jikl-tools#jikl-hotkeys. Do not install it yourself.
3. Run `jh cli setup-skill --dir <skills folder> --yes` with the skills folder that you read in this repository (for example .claude/skills for Claude Code, .github/skills for GitHub Copilot). If the repository already has a skills folder, use that one.
4. Read the saved file now: a running conversation may not load a new skill by itself.
5. Show me what changed (git diff, or the whole file when it is new) and wait for my OK before you commit it. If jh said there is nothing to do, tell me so and stop.
```

The skill is part of `jh`, so it always matches your version and nothing is downloaded. The copy here is for reading.

**License:** freeware, see [jikl-hotkeys/LICENSE](jikl-hotkeys/LICENSE). Free for personal and commercial use; you may
share the original package unchanged and free of charge, but not sell or change it. Versions up to 2.1.1 were released
under the MIT License. **Use it at your own risk:** it comes as is, without any warranty, and the author is not liable
for any damage, lost data or leaked secrets. Keep your master password and recovery key safe and make backups: nobody
can recover the vault for you.

### git-tools

A bash helper behind git aliases such as `git new`, `git sw`, `git up`, `git dif` and `git done`. It puts your branches
under a personal prefix (`dog` → `user/you/dog`), protects shared branches (`main`, `dev`, …) and asks before anything
that could lose uncommitted changes. Prefixes pick exactly the branch you mean: `l:main` is your local `main` without
a fetch, `r:dog` fetches and uses `origin/user/you/dog`, and `n:dog` is plain `dog` without the prefix.

1. Download `git-tools-<version>.zip` from the newest `git-tools/v…` release (needs Git for Windows).
2. Right-click the zip → **Properties** → tick **Unblock** → OK.
3. Extract it and run `GitToolsSetup.cmd` (English or Czech menu). It creates the configuration, installs
   `git-tools.sh` next to your `.gitconfig` and writes the aliases. Then `git h` shows the help.

To update, extract a newer zip and choose **Install** in the setup again; your configuration and aliases stay.
The full manual is `README.md` (English) or `README.cs.md` (Czech) inside the zip.

## Releases

- Every tool has its own tag prefix: `<tool>/v<version>`, e.g. `jikl-hotkeys/v1.0.0`. Filter the
  [releases](https://github.com/JiKl-coding/jikl-tools/releases) by the tool name to see only its versions.
- Packages come with a `.sha256` checksum where it makes sense; compare it before running something you downloaded.
