+++
date = '2026-12-31T17:26:39-05:00'
draft = false
title = 'Launch Codex, Claude Code, and OpenCode from Winc, Step by Step'
tags = ['winc', 'macos', 'codex', 'claude-code', 'opencode']

[params.cover]
  image = "banner.jpg"
  alt = "Launch Codex, Claude Code, and OpenCode from Winc, Step by Step"
  relative = true
+++

I built a small Winc plugin that puts Codex, Claude Code, and OpenCode one click away on the toolbar. Each button opens the agent's real CLI in Winc's integrated terminal, so I keep the full TUI: OpenCode's `/models`, the pickers, the keybindings, all of it. I tested this on Winc 0.4.0 on macOS 15.

Winc also ships an official `winc.agent` panel. That one is an ACP client with its own chat panel, reviewed diffs, Keep/Reject, and permission cards. It is a different trade. It does not reproduce the CLI's TUI, and the TUI is where I live, so a launcher plugin is the route I took.

The plugin is declarative. That means no background code of my own running inside the editor. It only wakes up when I click one of its buttons, and the whole thing is three files in one folder. This post walks through building it, with a check at the end of each step.

## Step 1: Create the plugin folder

Winc loads global plugins from a per-user folder. On macOS the path has a space in it, so quote it every time:

```bash
mkdir -p "$HOME/Library/Application Support/winc/plugins/ai-launchers"
cd "$HOME/Library/Application Support/winc/plugins/ai-launchers"
```

In Finder or Winc's file picker, press Command + Shift + G and paste `~/Library/Application Support/winc/plugins` to jump straight into the hidden `~/Library` folder.

The same layout exists on the other platforms. Linux uses `$XDG_CONFIG_HOME/winc/plugins/<plugin-id>/`, which defaults to `~/.config/winc/plugins/<plugin-id>/`. Windows uses `%APPDATA%\winc\plugins\<plugin-id>\`.

Check: you are standing in an empty `ai-launchers` folder inside Winc's plugins directory. Every installable Winc v1 plugin folder holds three non-empty UTF-8 files, and the next step creates all three.

## Step 2: Write plugin.json

This is the manifest. It defines the settings, the profile picker, the three commands, and the three toolbar buttons. I put all three agents in one plugin, `ai-launchers`, so I enable it once, grant the `process` permission once, and configure every binary path on a single Settings page.

Save this as `plugin.json` in the folder:

```json
{
  "$schema": "https://winc.si/schema/plugin.schema.json",
  "manifestVersion": 1,
  "type": "declarative",
  "winc": ">=0.1.0",
  "id": "ai-launchers",
  "name": "AI Agent Launchers",
  "version": "0.1.0",
  "description": "Adds toolbar buttons to launch Codex CLI, Claude Code, and OpenCode in the integrated terminal.",
  "license": "MIT",
  "permissions": ["process"],
  "contributes": {
    "settings": [
      {
        "key": "codexBinary",
        "type": "string",
        "title": "Codex binary path",
        "default": "codex"
      },
      {
        "key": "codexDefaultProfile",
        "type": "choice",
        "title": "Codex default profile",
        "options": ["default", "openrouter"],
        "default": "openrouter"
      },
      {
        "key": "claudeBinary",
        "type": "string",
        "title": "Claude binary path",
        "default": "claude"
      },
      {
        "key": "opencodeBinary",
        "type": "string",
        "title": "OpenCode binary path",
        "default": "opencode"
      }
    ],
    "inputs": [
      {
        "key": "codexProfile",
        "type": "choice",
        "title": "Select Codex profile",
        "options": ["default", "openrouter"],
        "default": "${setting:codexDefaultProfile}"
      }
    ],
    "commands": [
      {
        "id": "ai-launchers-codex",
        "title": "Run Codex CLI",
        "command": "${setting:codexBinary}",
        "args": ["--profile", "${input:codexProfile}"],
        "cwd": ".",
        "in": "terminal",
        "env": { "TERM": "xterm-256color" }
      },
      {
        "id": "ai-launchers-claude",
        "title": "Run Claude Code",
        "command": "${setting:claudeBinary}",
        "args": [],
        "cwd": ".",
        "in": "terminal",
        "env": { "TERM": "xterm-256color" }
      },
      {
        "id": "ai-launchers-opencode",
        "title": "Run OpenCode",
        "command": "${setting:opencodeBinary}",
        "args": [],
        "cwd": ".",
        "in": "terminal",
        "env": { "TERM": "xterm-256color" }
      }
    ],
    "buttons": [
      {
        "command": "ai-launchers-codex",
        "title": "Codex",
        "where": "toolbar"
      },
      {
        "command": "ai-launchers-claude",
        "title": "Claude",
        "where": "toolbar"
      },
      {
        "command": "ai-launchers-opencode",
        "title": "OpenCode",
        "where": "toolbar"
      }
    ]
  }
}
```

A few details in there are load-bearing, because Winc's built-in validator enforces them. At the top level I include `manifestVersion`, `type`, `winc`, `id`, `name`, `version`, `license`, and `permissions: ["process"]`. That permission is what lets the commands start programs. I do not include an `author` field; the validator rejects it.

In `settings` and `inputs`, the identifier field is `key`, not `id`, and the picker label is `title`, not `prompt`. In `commands`, the `id` cannot contain a dot, so `ai-launchers-codex` uses hyphens. The terminal target is `"in": "terminal"`, not `"output": "terminal"`. There is no `"shell": true`, because with the `process` permission a command has to be a single program call with `args`. There is no string entry in `requires` either, since that field expects objects. And `cwd` is `"."`, not `"${workspaceFolder}"`, which can pass through unexpanded on macOS and fail with `os error 2`.

In `buttons`, the allowed keys are `command`, `where`, `title`, `icon`, and `when`. I use `"where": "toolbar"` and `title`. The names `id`, `label`, `location`, and `tooltip` do not belong there.

One name to adjust to your own setup: `openrouter`. It has to match a real profile file in your Codex config, for example `~/.codex/openrouter.config.toml`, which `codex --profile openrouter` loads. The `default` option is the base `~/.codex/config.toml`; no `default.config.toml` is needed, because Codex silently falls back to the base config when a profile file is missing. Change the `options` and `default` values in both `settings` and `inputs` to the profile names you actually use.

Check: `plugin.json` parses as JSON and the profile names match files under `~/.codex/`.

## Step 3: Add README.md and LICENSE

Winc shows the README in Settings, under Plugins, so I keep it short and practical. Save this as `README.md`:

```markdown
# AI Agent Launchers

Declarative Winc plugin that adds **Codex**, **Claude**, and **OpenCode** toolbar buttons to launch CLI coding agents in the integrated terminal.

## Setup

1. Place this folder in Winc's plugins folder (or use **Settings → Plugins → Add Plugin → Load Development Plugin** for a folder outside it).
2. Open **Settings → Plugins → Installed**, turn on **AI Agent Launchers**, and approve the `process` permission.
3. On macOS GUI launches, if an agent is installed with `nvm` or another version manager, set its binary path in plugin settings to a wrapper script that sets up `PATH`.
```

The third file is `LICENSE`, and its text has to match the `"license"` field in `plugin.json`. Mine says MIT, so I save the standard MIT text with my own year and name in the copyright line.

Check: the folder now holds exactly the three files, `plugin.json`, `README.md`, and `LICENSE`, and none of them is empty.

## Step 4: Fix the macOS GUI PATH problem before it bites

This is the step people skip, then lose an hour on. When Winc starts from Finder or the Dock, it does not inherit my interactive shell's `PATH`. An agent installed through `nvm` or another version manager then fails with `command not found`, even though the same command works fine in my terminal.

The fix is a small wrapper script that prepares `PATH` and then `exec`s the agent. For Codex:

```bash
mkdir -p ~/.winc
cat > ~/.winc/run-codex.sh <<'EOF'
#!/usr/bin/env bash
# nvm-managed Node CLIs:
export NVM_DIR="$HOME/.nvm"
[ -s "$NVM_DIR/nvm.sh" ] && . "$NVM_DIR/nvm.sh"
# Or prepend custom bin directories instead of using nvm:
# export PATH="$HOME/.local/bin:$HOME/.opencode/bin:$HOME/.hermes/node/bin:$PATH"
exec codex "$@"
EOF
chmod +x ~/.winc/run-codex.sh
```

Then in Winc I open Settings, Plugins, Installed, AI Agent Launchers, Settings, and set Codex binary path to the full absolute path, for example `/Users/<you>/.winc/run-codex.sh`. The same pattern works for the other two: a wrapper ending in `exec claude "$@"` or `exec opencode "$@"`, with its path in the matching binary setting.

There is a simpler alternative when I do not want wrappers at all. I start Winc from a shell that already has my full `PATH` by running `winc .` from the project folder.

Check: run the wrapper once from a plain terminal, `~/.winc/run-codex.sh --version`, and confirm Codex answers. If it works there, it will work from the button.

## Step 5: Validate, enable, and click

A folder sitting in Winc's plugins directory loads automatically as an installed plugin. I restart Winc, or reload plugins, then open Settings, Plugins, Installed. The Add Plugin, Load Development Plugin route is only for a folder kept outside the plugins directory. Pointing it at a folder already inside reports that the plugin is already loaded as installed, which confused me the first time.

Before enabling, I run the validator:

```bash
winc plugin check "$HOME/Library/Application Support/winc/plugins/ai-launchers"
```

A clean manifest prints `0 errors, 0 warnings`. If `winc` is not on your `PATH`, call the app binary directly: `/Applications/winc.app/Contents/MacOS/winc plugin check ...` with the same folder argument.

Then I confirm there are zero yellow warning triangles in the Overview tab, turn on AI Agent Launchers, and approve the `process` permission. Three buttons appear on the plugin toolbar directly below the editor tabs: Codex, Claude, and OpenCode. Clicking Codex asks which profile to use, with my configured default already selected, then opens the CLI in the integrated terminal. Shortcuts for the commands live in Settings, under Shortcuts, if clicking is not fast enough.

Adding a fourth agent later is mechanical. I duplicate one entry in `settings`, `commands`, and `buttons` with a new hyphenated command ID, for example `ai-launchers-kiro` or `ai-launchers-dsh`, save, and reload the plugin.

Check: the validator prints `0 errors, 0 warnings`, all three buttons show on the toolbar, and each one opens its agent in the terminal with the TUI intact.

## One launcher at a time

There is a per-agent variant of this same pattern, `codex-launcher`, with one settings entry per binary, one profile input, a single command `codex-launcher-run`, and a single Codex button. It is a good minimal first plugin, or the right shape if you want each agent in its own plugin. Command IDs are globally unique across plugins, so the IDs have to differ between the two.

The rule that matters: enable either `ai-launchers` or `codex-launcher`, not both. Two enabled launchers means duplicate Codex toolbar buttons, and then I am guessing which one I clicked.

## When the validator complains

Most failures I hit map to one line each. `missing required field "winc"` means adding `"winc": ">=0.1.0"` at the top level. An unknown key error for `author`, `id`, or `label` means removing `author`, renaming `id` to `key` in `settings` and `inputs`, renaming `prompt` to `title` in `inputs`, and using `command`, `where`, and `title` in `buttons`. A complaint that command and dialog ids can't contain a dot means replacing dots with hyphens. `missing required field "in"` means `"in": "terminal"` instead of `"output": "terminal"`.

Two more. If `requires` must be an object, remove `"requires": ["process"]` from the command. If the command isn't a single program call, remove `"shell": true` and keep `"permissions": ["process"]` at the top level. A `Couldn't start "/bin/bash"` error ending in `os error 2` points at `cwd`: change `"${workspaceFolder}"` to `"."`. And `codex: command not found` on a GUI launch sends me back to Step 4 and the wrapper script. A profile that silently loads the default model means the `options` values do not match the actual profile file names in `~/.codex/<profile>.config.toml`; a missing profile file falls back to the base config without an error.

That is the whole plugin. Three files, one permission, three buttons, and my agents open where my code already is, with their real terminals and every TUI command working.

## References

- [How to Create an Agent Harness Plugin for Winc (macOS)](https://github.com/robertluwang/hands-on-ai/blob/main/winc/winc_plugin_agent_harness.md), my full guide in hands-on-ai

[![Buy Me A Coffee](https://cdn.buymeacoffee.com/buttons/v2/default-yellow.png)](https://buymeacoffee.com/robertluwang)
