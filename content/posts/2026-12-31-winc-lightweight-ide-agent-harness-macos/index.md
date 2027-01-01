+++
date = '2026-12-31T18:30:33-05:00'
draft = false
title = 'Winc on macOS: A Lightweight IDE Plus an Agent Harness, Step by Step'
tags = ['winc', 'macos', 'agent-harness', 'acp', 'opencode']

[params.cover]
  image = "banner.jpg"
  alt = "Winc on macOS: A Lightweight IDE Plus an Agent Harness, Step by Step"
  relative = true
+++

I use Winc as two things at once: a lightweight coding IDE, and an agent harness around the CLI agents I already have. Codex, Claude Code, OpenCode, Pi, Antigravity, GitHub Copilot, and Grok all keep their own logins and config. Winc gives them a panel, a terminal, diffs I can review, and one editor window to work in. This is my setup on Winc 0.4.0 on macOS, x86_64, checked against the installed app and my real config files on December 31, 2026.

The short version first. There are two tracks, and I use both. Track A is the official `winc.agent` panel, an Agent Client Protocol (ACP) client for review-first work: structured diffs, per-file Keep or Reject, permission cards, model dropdowns, chat history. Track B is the integrated terminal, where the agents run as their real CLIs with the full TUI. Neither track replaces the other, and knowing which one I am in saves real confusion later.

## Step 1: Know what Winc is, and what it is not

Winc is a native Rust code editor. The pieces show in the app bundle: `winc-core`, `winc-syntax`, and `winc-backend` for editing and syntax highlighting, a separate `winc-pty` helper for the integrated terminal, `winc-server` and `winc-watch` for SSH remote work, and `winc-preview` for native Markdown, SVG, image, PDF, Word, and spreadsheet previews. Plugins such as `winc.agent`, `winc.markdown-export`, and `winc.ipynb` sit on top as optional extensions.

Just as important is what is not there. Config is JSON, not TOML. There is no `~/.config/winc/`, no `config.toml`, no `tasks.toml`, no `quick-launchers.toml`, and no built-in task runner. Plugins are directories holding `plugin.json`, `README.md`, and `LICENSE`, not single-file TOML manifests. The `winc` CLI opens files and folders and handles plugin authoring; it has no plugin install or disable commands. If a tutorial shows you a TOML schema for Winc, it is describing a different program.

Global modules can be turned off one by one in Settings, under Modules: Git, terminal, SSH remote, LSP, plugins, and the rest. That is the lightweight part in practice. I keep what I use and switch off what I do not.

Check: `winc --version` prints `0.4.0`. If the command is not on your `PATH`, the binary is `/Applications/winc.app/Contents/MacOS/winc`, and the command palette has an action to install the shell command.

## Step 2: Learn where the files live

On macOS everything sits under `~/Library/Application Support/winc/`. The ones I actually touch:

- `config.json` for global settings
- `state.json` for app state: approved plugin permissions, sessions, windows, tabs, recent folders, trusted repos
- `plugins/<plugin-id>/` for installed plugins
- `shell/bash/winc.bash` for shell integration, OSC 7 plus OSC 133, which gives the terminal command, exit-code, and working-directory tracking
- `terminals/` and `backups/` for saved terminal buffers and backup metadata

The agent side keeps its own files: MCP servers in `~/.config/winc-agent/mcp.json`, remembered choices and recent sessions in `~/.cache/winc-agent/state.json`, the cached ACP registry in `~/.cache/winc-agent/registry.json`, and adapter programs under `~/.cache/winc-agent/agents/`. A project can add overrides in `<project>/.winc/config.json` and run configurations in `<project>/.winc/run.json`.

My `config.json` is small, and that is the point:

```json
{
  "terminal": { "enabled": true },
  "git": { "enabled": true },
  "keyboard": { "keymap": "vscode" },
  "plugins": {
    "enabled": true,
    "active": {
      "ai-launchers": true,
      "codex-launcher": false,
      "winc.agent": true,
      "winc.markdown-export": true
    }
  },
  "theme": "dark"
}
```

Keyboard behavior comes from `keyboard.keymap`, mine is `"vscode"`, not from a keybinding table in this file. Telemetry is controlled by environment, `DO_NOT_TRACK` and `WINC_TELEMETRY`, plus `telemetry.json`, not by a config section.

The CLI is equally plain: `winc .` opens the current folder, `winc file.rs:12:5` a file at a line and column, `winc -d a.txt b.txt` a diff, `winc -w file` waits for tabs to close so it can act as a Git editor, and `cargo build 2>&1 | winc -` pipes stdin into a tab. Plugin authoring adds `winc plugin new`, `check`, `pack`, and `import-vscode`.

Check: open `~/Library/Application Support/winc/config.json` and confirm the `plugins.active` map matches what Settings, under Plugins, shows as enabled.

## Step 3: Track A, the winc.agent panel

`winc.agent` is an ACP client in a right-hand panel. It is not a model-provider gateway. It starts coding-agent processes and talks ACP to them, so the models, logins, and API keys are whatever each agent CLI already uses. My installed copy is version 1.3.0, and the registry already offers 1.7.0, which I can take from Settings, under Plugins, when I want it.

How it runs my existing agents took a while to pin down. The panel loads the ACP agent list from `cdn.agentclientprotocol.com`, at most once a day, and caches it; mine holds 46 agents. When I pick one, three things can happen. If the program speaks ACP and is on `PATH`, the way `opencode` does, the panel uses my installed program. If it needs an adapter, the panel installs an npm adapter under `~/.cache/winc-agent/agents/` (mine: `codex-acp-2.18.0`, `claude-acp-0.120.1`, `pi-acp-0.0.36`), and the adapter launches my own CLI from `PATH` when new enough, so my login and version run. Otherwise it downloads the agent from the registry, verifies the SHA-256, and unpacks it into the cache. Add custom in the picker runs any ACP command with my own arguments.

My CLIs stay where they always were, mostly in `~/.local/bin`: Codex, Claude Code, Pi, Antigravity's `agy`, `copilot`, and `grok`, with OpenCode in `~/.opencode/bin`. The panel remembers a model per agent, mine currently `opencode/deepseek-v4.1-flash-free` for OpenCode and `openrouter/nvidia/nemotron-3-ultra-550b-a55b:free` for Pi.

Models and keys follow the same rule: they live with the agent, not the panel. The model, thinking, and mode dropdowns beside Send come from what the selected ACP agent reports; the plugin only remembers my choice. The plugin never stores API keys. Its three key-file settings, for Anthropic, OpenAI, and Gemini, point at files containing only a key, and at agent start it passes `ANTHROPIC_API_KEY`, `CODEX_API_KEY`, or `GEMINI_API_KEY` to that agent process. With no Claude key file set, it passes `ANTHROPIC_API_KEY` empty on purpose, so a stray environment key is not picked up by accident. I have none of the three configured.

OpenRouter is not a `winc.agent` provider, and this is where people go looking in the wrong place. To use OpenRouter with Codex, I configure the Codex CLI itself. My `~/.codex/openrouter.config.toml` selects `model_provider = "openrouter"`, `model = "deepseek/deepseek-v4-flash"`, and `env_key = "OPENROUTER_API_KEY"`, and I launch it with:

```bash
codex --profile openrouter
```

The `default` profile needs no file: `codex --profile default` reads `~/.codex/config.toml`, and a missing profile file falls back to the base config without an error.

The other CLIs keep their own provider config the same way, under `~/.config/opencode/`, in `~/.claude/settings.json`, and so on. The panel simply inherits what those programs do.

Daily use is a short loop. I open the project with `winc .`, click the agent button at the right end of the status bar, and pick an agent. Alt+Cmd+I attaches the selection, or the current `file:line`, to the next message; images attach by menu, paste, or drag. Enter sends, Shift+Enter makes a newline, messages queue while the agent works, and permission cards offer Allow once, Deny, and Preview changes. Changed files collect under the chat with per-file Keep or Reject, and I treat that review list as the source of truth.

Check: pick an agent in the panel, attach a selection with Alt+Cmd+I, and confirm the model dropdown shows the model you remembered for that agent.

## Step 4: Respect the ACP and TUI boundary

This is the one misunderstanding that cost me the most time. Winc is an ACP client, not the CLI's TUI. The panel launches the agent's ACP mode, for OpenCode that is `opencode acp`, and renders the chat itself. TUI-only features do not carry over.

Slash commands in the panel are only what the agent advertises over ACP. For OpenCode that means my project's custom commands, the built-in `/compact`, and skills. It does not mean TUI-local commands such as `/models`, `/agents`, `/sessions`, `/new`, `/undo`, or `/editor`. Typing `/models` in the panel sends the literal text `/models` as an ordinary prompt. It can look like it works, because the model may then call its own models tool, but no picker opened. Model, thinking level, and mode switch through the compact dropdowns under the chat input instead, and `Ctrl+X M` is TUI-only too. The same applies to Claude Code, Codex, and Pi: a TUI-only command is absent from the ACP slash list unless the agent advertises it.

If I want a `/models`-like entry in the panel's slash list, I can add a custom OpenCode command named `models` in my OpenCode config. It appears as a prompt command, not a picker. When I need the real picker, I go to Track B.

Check: type `/` in the panel and read the list. Everything there came from the agent over ACP. Anything missing is a TUI command, not a bug.

## Step 5: Add MCP servers

Every `winc.agent` chat gets a built-in `winc` MCP server, read-only: the active document and selections, unsaved text, pending changes, and all folders in the window. Extra servers go in `~/.config/winc-agent/mcp.json` in standard MCP format:

```json
{
  "mcpServers": {
    "postgres": {
      "command": "npx",
      "args": ["-y", "some-server"],
      "env": { "DATABASE_URL": "${DATABASE_URL}" }
    },
    "issues": {
      "url": "https://example.com/mcp",
      "headers": { "Authorization": "Bearer ${file:~/.issues-token}" }
    }
  }
}
```

A server is either `command` with `args` and `env`, or `url` with `headers` over HTTP, unless `type` is `"sse"`. `${NAME}` reads an environment variable, `${NAME:-text}` gives a fallback, and `${file:path}` injects a file's contents, keeping the token out of the JSON. The MCP servers section below the agent list shows each server's tools or error, with per-agent switches; changes apply to new chats, Reconnect to the open one.

Check: open the MCP servers section in the panel and confirm each server lists its tools, with no error row.

## Step 6: Track B, agents in split terminals

The integrated terminal is where the agents run as themselves. I toggle it with Ctrl+` under the VS Code keymap, split it right or down, and drag files or selections from the file tree or Git view into a terminal to insert quoted paths. My layout is editor on the left, agent panel on the right for reviewed changes, and a terminal split at the bottom right for long-running commands and tests. The Git panel handles continuous diffs, staging, commits, branches, and worktrees, and I use one worktree per agent task so parallel agents do not step on each other.

For one-click launches I built a small declarative plugin, `ai-launchers`, with Codex, Claude, and OpenCode toolbar buttons that open each CLI in the integrated terminal. Its only permission is `process`, its commands use `"cwd": "."` and `"in": "terminal"`, and it validates cleanly with `winc plugin check`. A per-agent variant, `codex-launcher`, exists as the minimal example, and only one of the two stays enabled, or duplicate Codex buttons appear. The full build is in my earlier post, [Launch Codex, Claude Code, and OpenCode from Winc, Step by Step](https://robertluwang.github.io/artark-ai/posts/2026-12-31-winc-ai-launchers-plugin-macos/).

Plugins follow the directory layout from Step 2: a declarative `plugin.json` with features under `contributes`, or a code plugin declaring a `main` command per operating system. Installation, updates, and removal happen in Settings, under Plugins. The registry behind it is `DEEIX-AI/winc-registry`, and its per-plugin TOML files are only registration pins; the real manifest is always the `plugin.json` in the plugin folder.

One security note I keep in mind. `winc.agent` holds approved `file` scope `all`, `edit`, `terminals`, and `process` permissions, and agents run commands under my user account. I only connect agents and CLIs I trust, I never put keys in `config.json` or plugin JSON, and I remember that session data can contain prompts and paths.

Check: open a terminal split, run `codex --profile openrouter`, and confirm the full TUI comes up inside Winc, pickers and all.

## When something does not start

Most failures map to one line each. `winc: command not found` means using `/Applications/winc.app/Contents/MacOS/winc` or installing the shell command from inside Winc, since Dock launches do not read `~/.bashrc`. An agent failing after a Dock launch means starting Winc with `winc .` from a terminal, or a wrapper script in `~/.winc/` that sets up `PATH`. A wrong Codex model usually means the profile name does not match a file: mine is `~/.codex/openrouter.config.toml`, selected with `--profile openrouter`; a missing profile file silently falls back to the base config. A missing panel means checking the `plugins.active` map, then restarting. A broken MCP server means checking `~/.config/winc-agent/mcp.json` and using Reconnect. A validation error means `winc plugin check` on the folder, and its `winc` constraint against app 0.4.0.

That is the whole harness. A light editor that stays out of the way, an ACP panel when I want review and structure, real terminals when I want the agents exactly as they are, and my existing CLI logins and configs doing the heavy lifting underneath.

## References

- [Winc Master Guide (macOS)](https://github.com/robertluwang/hands-on-ai/blob/main/winc/winc_master_guide_macos.md), my full reference in hands-on-ai
- [How to Create an Agent Harness Plugin for Winc (macOS)](https://github.com/robertluwang/hands-on-ai/blob/main/winc/winc_plugin_agent_harness.md), the launcher plugin tutorial

[![Buy Me A Coffee](https://cdn.buymeacoffee.com/buttons/v2/default-yellow.png)](https://buymeacoffee.com/robertluwang)
