+++
date = '2026-12-19T12:15:31-05:00'
draft = false
title = 'DeepSeek Harness on Windows 11: Desktop App, Free Model, and a Working TUI'
tags = ['deepseek', 'windows', 'openrouter', 'ai-agents', 'free-models']

[params.cover]
  image = "banner.png"
  alt = "DeepSeek Harness on Windows 11: Desktop App, Free Model, and a Working TUI"
  relative = true
+++

**Update, December 21, 2026:** the web search setup in this post was wrong. Tavily keyless does not work in DSH, and leaving the search provider on Automatic billed me $3.99 in one day through OpenRouter's web search tool, even though the model was free. The corrected setup, with a capped OpenRouter key and my own Tavily key on the free plan pinned in both the desktop and TUI profiles, is in [My Free DSH Setup Billed Me $3.99: Fixing Web Search on Windows](https://robertluwang.github.io/artark-ai/posts/2026-12-21-dsh-free-search-billing-fix/). The search paragraphs below have been corrected to match. The launcher, TUI, and sandbox parts of this post still stand as written.

Two days ago I wrote up [installing DeepSeek Harness on macOS 13](https://robertluwang.github.io/artark-ai/posts/2026-12-17-deepseek-harness-dsh-macos-13-free/) and running it for free. Windows 11 turned out to be a different puzzle. The desktop app itself is the easy part. The hard part is the interactive terminal UI, the TUI, because the launcher the desktop app installs cannot give a terminal program the one thing it needs most: a real console. This post is the setup that works on my machine, with DSH `0.3.0-rc.4`, a free model through OpenRouter, web search through my own Tavily free plan, and a `dsh-tui` command I can run from any project folder. It also avoids installing a system-wide Node.js, which matters to me. Everything below reuses the runtime DSH already ships.

## Why the obvious launcher fails

The default `dsh.cmd` installed by the Windows desktop app invokes `DeepSeek Harness.exe` with `ELECTRON_RUN_AS_NODE=1`. That trick works fine for plain CLI commands. The problem is that `DeepSeek Harness.exe` is a Windows GUI binary, built for the `/SUBSYSTEM:WINDOWS` subsystem, so it has no console attached. Inside it, `stdin.isTTY` and `stdout.isTTY` are both `undefined`, and a TUI that checks for an interactive terminal gives up with a `no-interactive-tty` error. No flag fixes that. The binary is simply the wrong shape for the job.

The fix is a second, console-native copy of the CLI. I install the `@deepseek-ai/dsh` package into a local folder, `%USERPROFILE%\.dsh-cli`, and run it with the console `node.exe` that DSH bundles inside its own installation. That `node.exe` is a normal console program, so the TUI gets a real TTY and starts properly.

That leaves me with two `dsh` commands, and keeping them straight is most of the battle. The original desktop `dsh.cmd`, under `runtime\cli\bin`, is the one to use for `dsh plugin` commands, because it already wires up DSH's internal `pnpm` shim. The console-native copy in `.dsh-cli` is the one that launches the interactive TUI with `--profile pi-tui`. Plugins go through the first, the terminal session runs on the second, and neither one needs a separate Node.js install on the machine.

One more thing to know before touching settings. On `0.3.0-rc.4`, each client has its own profile folder under `%USERPROFILE%\.dsh\profiles\`, with its own plugins and a `cordis.patch.yml`, while API keys live in the shared `%USERPROFILE%\.dsh\.credentials.yaml` as named references. The desktop app is configured in its Settings UI. The TUI has no settings card for the search plugin, so its profile file gets edited by hand and its background host restarted. The December 21 post linked above has the exact entries.

## Part 1: The desktop and web app, on a free model

By default, DSH's `web_search` tool uses DeepSeek's native search backend, and that backend fails when the model comes from OpenRouter. So the first step is a search plugin in the `desktop` profile. The desktop app reads that profile, not `web`, and installing into the wrong one was part of my original mistake. Run this in CMD or Tabby:

```cmd
dsh plugin --profile desktop add dsh-web-search-plugin
```

If you want to confirm it landed, `dsh plugin --profile desktop why dsh-web-search-plugin` shows why the package is in the profile.

Then fully quit and restart the DSH desktop app. Open Settings, then Models, and add OpenRouter with a dedicated key capped at $1 to $2, so a search mistake cannot bill much before it stops. Add the free router model slug `openrouter/free` and set it as the default. That slug routes to whatever free model OpenRouter currently offers, so the setup survives changes in the free catalog without me editing model names every few weeks.

Next, open Settings, then Web search & fetch. Set the web search provider to Tavily, set auth mode to API key explicitly, and paste your own Tavily key from the free plan, which carries 1,000 credits a month. Keyless Tavily does not work in DSH, whatever this post originally said. Set the web fetch provider to local fetch, and click Save. Do not leave the provider on Automatic: with a non-DeepSeek model that routes search to a billed API. Then verify in OpenRouter Activity that a test search shows `$0.00` with no globe icon. The rest of this post is about getting the same thing in a terminal.

## Part 2: A console-native CLI from the bundled runtime

DSH already carries a console `node.exe` and a `pnpm.cjs` inside its installation folder, under `resources\runtime\primary-runtime\dependencies`. I use those two files to install the CLI package into my user profile. No global Node, no global npm, nothing added to the system beyond one folder I can delete later.

Create the folder and install `@deepseek-ai/dsh` into it:

```cmd
mkdir "%USERPROFILE%\.dsh-cli"

"%LOCALAPPDATA%\Programs\DeepSeek Harness\resources\runtime\primary-runtime\dependencies\node\bin\node.exe" "%LOCALAPPDATA%\Programs\DeepSeek Harness\resources\runtime\primary-runtime\dependencies\pnpm\bin\pnpm.cjs" add --dir "%USERPROFILE%\.dsh-cli" @deepseek-ai/dsh
```

Those paths are long and ugly, and I copy them rather than type them. That is the honest state of reusing a bundled runtime. The payoff is that the version of Node running my CLI is the one DSH itself was built and tested with.

The install is not quite done, because a few packages need their native build scripts approved, `node-pty` and the subprocess support among them. Run the approval step with the same bundled pair:

```cmd
"%LOCALAPPDATA%\Programs\DeepSeek Harness\resources\runtime\primary-runtime\dependencies\node\bin\node.exe" "%LOCALAPPDATA%\Programs\DeepSeek Harness\resources\runtime\primary-runtime\dependencies\pnpm\bin\pnpm.cjs" --dir "%USERPROFILE%\.dsh-cli" approve-builds
```

Press Space to select all four listed packages, `@deepseek-ai/dsh-subprocess-local`, `koffi`, `node-pty`, and `protobufjs`, then Enter, then confirm with `y`. Skipping this step leaves you with a CLI that starts and then fails the first time it tries to spawn a subprocess, which is a worse afternoon than approving four builds up front.

## Part 3: The TUI profile and a launcher

Version matching matters here. On DSH `0.3.0-rc.4` I use `@xmoon76/dsh-pi-tui@0.7.0`. The other TUI package, `@deepseek-harness-tui/dsh-tui@0.21.3`, only targets up to `0.3.0-rc.2`, so installing it against rc.4 is asking for a mismatch. Pin the version in the command and upgrade deliberately later.

Install the TUI and the search plugin into the `pi-tui` profile, using the original desktop `dsh` command so DSH's internal `pnpm` handles the profile setup:

```cmd
dsh plugin --profile pi-tui add @xmoon76/dsh-pi-tui@0.7.0
dsh plugin --profile pi-tui add dsh-web-search-plugin
```

Note that the search plugin goes into each profile separately. The `desktop` profile got it in Part 1, and `pi-tui` needs its own copy. Profiles are isolated on purpose, and this is where that isolation shows up as a second install command.

Now the launcher. I create a small `dsh-tui.cmd` wrapper inside DSH's existing `cli\bin` folder, which is already on my Windows `PATH`, so no extra `PATH` edit is needed and the TUI starts from any directory with full TTY support. I write the file with PowerShell `Set-Content` rather than CMD `echo` lines, because `Set-Content` writes the `%` environment variables into the file cleanly instead of letting CMD expand or mangle them while the file is being created:

```cmd
powershell -NoProfile -Command "Set-Content -Path \"$env:LOCALAPPDATA\Programs\DeepSeek Harness\resources\runtime\cli\bin\dsh-tui.cmd\" -Value '@echo off','set \"PATH=%LOCALAPPDATA%\Programs\DeepSeek Harness\resources\runtime\primary-runtime\dependencies\node\bin;%PATH%\"','\"%USERPROFILE%\.dsh-cli\node_modules\.bin\dsh.cmd\" --profile pi-tui %*'"
```

Then I verify the launcher resolves where I expect:

```cmd
where dsh-tui
```

That should print the `...\runtime\cli\bin\dsh-tui.cmd` path. If it prints something else, or nothing, the wrapper is not where `PATH` is looking, and fixing that first saves a confusing round of `dsh-tui` not being recognized.

The wrapper itself does two things. It puts the bundled `node\bin` folder at the front of `PATH` for that session, so the console-native `dsh.cmd` finds the right `node.exe`. Then it hands off to the `.dsh-cli` copy with `--profile pi-tui` and forwards whatever arguments I typed, with the paths resolving fresh each time the launcher runs.

With that in place, daily use is short. I `cd` into a project folder and run:

```cmd
dsh-tui
```

The TUI search configuration is the one part that cannot be done in a settings screen, because the plugin's card does not appear there. I edit `profiles\pi-tui\cordis.patch.yml` instead: `apiKeyEnv: OPENROUTER_API_KEY` on the OpenRouter provider so it reads the shared capped key, plus the same Tavily keyed entries the desktop profile got. Then the TUI background host has to be restarted, since it only reads that file when it starts and closing `dsh-tui` does not restart it. Inside the TUI, `/model`, singular, selects `openrouter/free`. The exact YAML and the restart script are in the December 21 correction post.

## Part 4: Windows sandbox permissions

On Windows 11, DSH enforces sandboxing through an ACL restricted-token runner, `@deepseek-ai/dsh-sandbox-windows-acl`. There are three modes, and the right one depends on how much I trust the session.

| Mode | Filesystem and shell access | Approval policy | Best used for |
| :--- | :--- | :--- | :--- |
| `read-only` | Reads files anywhere; blocks all file edits and mutating shell writes | Ask on restricted actions | Reviewing codebases, Q&A, and web searches with zero risk of accidental changes |
| `workspace-write` (default) | Edits files only inside the current working directory and temp folders; confines child shell processes with a Windows ACL restricted token | Ask before out-of-bounds actions | Daily coding, which is why I always `cd` into the project root before running `dsh-tui` |
| `danger-full-access` | Bypasses the Windows ACL sandbox completely; runs commands with my full Windows user permissions | Never, it auto-approves | Trusted personal projects, or when ACL restrictions such as `0xC0000142` / `STATUS_DLL_INIT_FAILED` block a child console tool under `workspace-write` |

I stay on `workspace-write` for normal work. It is the mode where the `cd` into the project folder actually means something, since that folder becomes the boundary for edits. `read-only` is for looking around a codebase I do not want touched. `danger-full-access` earns its name, so I treat it as an escape hatch for trusted projects and for the specific case where the ACL sandbox stops a console tool from starting at all, not as a daily default.

Switching the persistent default happens inside the TUI. Run `/settings`, go to Permissions / Sandbox, select `read-only`, `workspace-write`, or `danger-full-access`, then start a new session with `/new` or restart `dsh-tui` so the change takes effect.

For a single session, I can override the mode at launch instead:

```cmd
set DSH_PERMISSION_MODE=read-only
dsh-tui
```

That one is handy for a quick review session in a folder where I would otherwise be running with write access.

## The cheat sheet I actually use

| Task | Command |
| :--- | :--- |
| Start the interactive TUI from any project folder | `dsh-tui` |
| Verify the TUI launcher path | `where dsh-tui` |
| Switch model inside the TUI | `/model` |
| Change providers, search, or sandbox inside the TUI | `/settings` |
| Install a plugin into the TUI profile | `dsh plugin --profile pi-tui add <plugin-name>` |
| Install a plugin into the desktop profile | `dsh plugin --profile desktop add <plugin-name>` |
| Clean up an unused profile | `rmdir /s /q "%USERPROFILE%\.dsh\profiles\<unused-profile>"` |

The cleanup row is worth a word. While sorting out the TUI I created profiles I no longer use, and removing the profile folder is the whole uninstall for one. The same logic applies to the console CLI itself: deleting `%USERPROFILE%\.dsh-cli` and the `dsh-tui.cmd` wrapper takes the machine back to a plain desktop install, with no system Node left behind to explain.

## What to watch when versions move

This setup is pinned to a release candidate, and I treat it that way. The TUI package version has to match the DSH version, the search plugin has to be installed per profile, and each profile carries its own `cordis.patch.yml` that I can diff, as long as I remember the TUI host only reads it at startup. When DSH moves past `0.3.0-rc.4`, the first things I will recheck are whether `@xmoon76/dsh-pi-tui` still matches, whether the bundled runtime paths changed, and whether the desktop launcher has learned to allocate a console on its own. If that last one ever happens, the `.dsh-cli` folder and the wrapper can both go, and I will not miss them.

Until then, the split works. The desktop app handles the GUI side, `dsh-tui` gives me the same agent in a terminal inside whatever project I am working on, and both run on `openrouter/free` with search pinned to my own Tavily free plan and a capped key standing guard. Two launchers, one free model, no surprise search bill, and no system-wide Node install to maintain. For a Windows setup, I will take that trade.

[![Buy Me A Coffee](https://cdn.buymeacoffee.com/buttons/v2/default-yellow.png)](https://buymeacoffee.com/robertluwang)
