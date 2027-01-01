+++
date = '2027-01-01T16:09:21-05:00'
draft = true
title = 'Eight AI Agents from One Winc Toolbar Button, Step by Step'
tags = ['winc', 'macos', 'codex', 'grok', 'ai-agents']

[params.cover]
  image = "banner.jpg"
  alt = "Eight AI Agents from One Winc Toolbar Button, Step by Step"
  relative = true
+++

My first Winc launcher plugin put Codex, Claude Code, and OpenCode on the toolbar, one button each. That worked until I wanted more agents. Winc limits each toolbar bar to four plugin buttons, and I now rotate through eight agent CLIs. The other problem was profiles. I run Codex with its default config some days and an OpenRouter profile on others, and Grok the same way, xAI or OpenRouter. A plain launch button always picks the default.

So I rebuilt the plugin as **AI Agent Launchers**: one **Agents** toolbar button that opens a dialog. The dialog has profile selectors for Codex and Grok at the top and a **Run** button for each of the eight agents. Every agent starts in Winc's integrated terminal as its full TUI, not as a chat panel. That last part matters to me. The built-in `winc.agent` plugin talks ACP and gives me a chat panel, which is fine for some people, but the TUI is where the pickers, keybindings, and slash commands I already know live.

![AI Agent Launchers dialog with Codex and Grok profile selectors](https://raw.githubusercontent.com/robertluwang/winc-plugins/main/plugins/ai-launchers/screenshots/agents-dialog.jpg)

This post is the install and daily-use walkthrough. The plugin source is in my [winc-plugins](https://github.com/robertluwang/winc-plugins) repo, and the full design note is linked at the end.

## What you get

| Agent | Binary | How it launches |
| --- | --- | --- |
| Codex CLI | `codex` | `codex --profile <profile>`, where the dialog offers `default` or `openrouter` |
| Claude Code | `claude` | No extra arguments |
| OpenCode | `opencode` | No extra arguments |
| Pi | `pi` | No extra arguments, Pi uses its own configured defaults |
| GitHub Copilot | `copilot` | `copilot --disable-builtin-mcps --deny-url '*'` |
| Antigravity | `agy` | No extra arguments |
| Grok Build | `grok` | A wrapper sets `GROK_HOME` to `~/.grok` or `~/.grok-openrouter` |
| DSH | `dsh` | `dsh --profile pi-tui` by default |

Install only the agent CLIs you actually use. A missing one just shows an error in its terminal tab when you click Run, and the rest keep working.

## Step 1: Check the requirements

You need Winc v0.4.0 or later, on macOS or Linux. The plugin uses POSIX shell wrapper scripts, so there is no Windows build. If you use DSH, you also need Node.js, because DSH needs `node` on the path. The wrapper adds nvm's bin directories when they exist, which covers the common nvm install.

Check: Winc opens, and `winc --version` in a terminal reports 0.4.0 or newer. At least one agent binary, say `codex` or `claude`, runs from your normal terminal.

## Step 2: Install the plugin

Until the registry listing is live, install from the source repo. There are three ways, and the Git URL route is the one I use:

1. Open **Settings, then Plugins, then Add Plugin, then Install from Git URL**.
2. Paste this URL:

```text
https://github.com/robertluwang/winc-plugins.git
```

3. Enter `plugins/ai-launchers` in the **Path (optional)** field, because the repo holds more than one plugin and Winc needs to know which folder to load.

The other two routes work the same way. **Install from ZIP** takes the archive at `https://github.com/robertluwang/winc-plugins/archive/refs/heads/main.zip`. **Load Development Plugin** is for a local clone: clone the repo, choose that option, and select the `plugins/ai-launchers` folder. I use the development route when I am editing the plugin itself, since my edits show up without a reinstall.

Once the registry version is published, the same plugin will also show up under **Settings, then Plugins, then Browse** as **AI Agent Launchers**, and that becomes the one-click route.

Check: **AI Agent Launchers** appears in your installed plugins list.

## Step 3: Enable it and approve the permission

Installing is not the same as enabling. Turn **AI Agent Launchers** on, and approve the `process` permission when Winc asks. That permission is the whole point of the plugin: it starts agent processes in the terminal. The plugin itself is declarative, meaning there is no code of mine running inside the editor. It is a `plugin.json` manifest plus two small shell wrappers, and it only acts when you click.

Check: an **Agents** button sits on the Winc toolbar. One button for all eight agents is what keeps me under the four-button toolbar limit.

## Step 4: Launch an agent, with a profile if you want one

Click **Agents**. At the top of the dialog are two profile selectors, one for Codex and one for Grok. Pick a value, then click **Run** next to the agent you want. The dialog closes and a terminal tab opens with the agent running in the current project.

The profiles work like this:

- **Codex `default`** reads `~/.codex/config.toml`. **Codex `openrouter`** runs `codex --profile openrouter`, which reads `~/.codex/openrouter.config.toml`. One warning from experience: if that profile file is missing, Codex silently falls back to the base config, so a launch that looks like it ignored your profile usually means the file is not there.
- **Grok `xai`** sets `GROK_HOME=$HOME/.grok`. **Grok `openrouter`** sets `GROK_HOME=$HOME/.grok-openrouter`. Each directory holds its own `config.toml` with its provider, model, and API key settings, and the `scripts/grok-launcher.sh` wrapper exports the right one before starting `grok`.
- **DSH** has no selector in the dialog. It always launches with the profile from the plugin settings, `pi-tui` unless you change it, and profile folders live under `~/.dsh/profiles/`.

Claude Code, OpenCode, Pi, Copilot, and Antigravity ignore the profile fields and run with their own defaults. Winc remembers a non-default profile choice per project, so reopening the dialog in the same project shows your last selection. I keep one project on Codex `openrouter` and another on `default`, and I never re-pick.

![Agent terminals running in Winc integrated terminal tabs](https://raw.githubusercontent.com/robertluwang/winc-plugins/main/plugins/ai-launchers/screenshots/agents-running.jpg)

Check: the agent's TUI fills a terminal tab, and for Codex or Grok the model and provider match the profile you picked, not the default.

## Step 5: Adjust the settings

Open **Settings, then Plugins, then Installed, then AI Agent Launchers, then Plugin Settings**. There are eleven settings. Eight are binary paths, one per agent, each defaulting to the plain command name: `codex`, `claude`, `opencode`, `pi`, `copilot`, `agy`, `grok`, and `dsh`. Set an absolute path here when an agent lives somewhere unusual, or when you keep two builds of the same CLI and want the plugin to use a specific one.

The other three settings are defaults: **Codex default profile** (`default`), **Grok default profile** (`xai`), and **dsh profile** (`pi-tui`). These decide what the dialog preselects and which DSH profile launches, so set them to whatever you reach for most and the dialog becomes a single click.

Check: change the Codex default profile to `openrouter`, reopen the dialog, and the selector already shows `openrouter`.

## When an agent does not start: PATH and API keys

The most common failure is a binary that works in your terminal but not from the plugin. Winc launched from Finder or the Dock starts with a minimal `PATH`, just `/usr/bin:/bin:/usr/sbin:/sbin`. The plugin's wrapper scripts, `scripts/run-agent.sh` and `scripts/grok-launcher.sh`, prepend the usual install locations before launching:

```text
~/.local/bin
~/.opencode/bin
~/.cargo/bin
~/.bun/bin
~/.hermes/node/bin
~/.volta/bin
/opt/homebrew/bin
/usr/local/bin
~/.nvm/versions/node/*/bin
```

That covers Homebrew, cargo, bun, volta, and nvm installs. If your agent lives somewhere else, put its absolute path in the plugin settings from Step 5 instead of fighting the wrapper.

The second failure is a missing API key. The wrappers do not read `~/.bashrc` or `~/.zshrc`, on purpose, so a key you export in your shell startup file is not automatically in Winc's environment. Either the key needs to be in the environment Winc itself was launched with, or, simpler, configure it in the agent's own config files. My Codex and Grok profiles keep their provider and key settings in their profile folders, which is exactly why the profile switch works cleanly from a dialog.

Check: launch the agent that failed. If it starts, you fixed the right layer. If it still complains about a key, the key is in your shell startup file and nowhere the agent can see.

## How it is put together

For anyone who wants to fork it, the layout is small:

```text
winc-plugins/
└── plugins/
    └── ai-launchers/
        ├── CHANGELOG.md
        ├── LICENSE
        ├── README.md
        ├── plugin.json
        └── scripts/
            ├── run-agent.sh
            └── grok-launcher.sh
```

The manifest id is `robertluwang.ai-launchers`, it requires Winc `>=0.4.0`, targets macOS and Linux, and asks for the `process` permission only. Inside `contributes` it declares the eleven settings, two dialog input fields for the profiles, eight terminal commands wired through the wrappers, one dialog, and one toolbar button. No build step, no dependencies.

Before I push a change, I validate from the repo root:

```sh
winc plugin check plugins/ai-launchers
winc plugin pack plugins/ai-launchers
```

Publishing an update is then a version bump in `plugin.json`, a `CHANGELOG.md` entry, a push to the `winc-plugins` repo, and updating the version and commit in the registry registration file. The plugin is MIT licensed, so take it and adapt the agent list to your own rotation. Swapping an agent is mostly a settings entry, a command entry, and a Run button in the dialog.

I still use the earlier three-button setup in my head as the simple version, and I wrote that build up in [Launch Codex, Claude Code, and OpenCode from Winc, Step by Step](https://robertluwang.github.io/artark-ai/posts/2026-12-31-winc-ai-launchers-plugin-macos/). For how Winc itself fits into my setup as a lightweight IDE plus agent harness, see [Winc on macOS: A Lightweight IDE Plus an Agent Harness, Step by Step](https://robertluwang.github.io/artark-ai/posts/2026-12-31-winc-lightweight-ide-agent-harness-macos/). Eight agents from one button, each in its real TUI, with the profile chosen at launch: that is the version I open every day now.

## References

- [AI Agent Launchers, Winc Plugin Design](https://github.com/robertluwang/hands-on-ai/blob/main/winc/winc_ai_launchers_plugin_design.md), the full design note this post is based on
- [robertluwang/winc-plugins](https://github.com/robertluwang/winc-plugins), the plugin source repo

[![Buy Me A Coffee](https://cdn.buymeacoffee.com/buttons/v2/default-yellow.png)](https://buymeacoffee.com/robertluwang)
