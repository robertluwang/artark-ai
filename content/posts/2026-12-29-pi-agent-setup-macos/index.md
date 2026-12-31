+++
date = '2026-12-29T19:24:57-05:00'
draft = false
title = 'Set Up the Pi Agent on macOS, Step by Step'
tags = ['pi', 'macos', 'openrouter', 'tavily', 'mcp', 'coding-agent']

[params.cover]
  image = "banner.png"
  alt = "Set Up the Pi Agent on macOS, Step by Step"
  relative = true
+++

Pi is a coding agent that runs in your terminal. You give it a task and a folder to work in. It reads files, runs shell commands, edits code, and works through a job in steps. I already use Pi on a Linux machine with free OpenRouter models. This post is the macOS version of the same setup: install Pi, connect it to OpenRouter so it has a model to think with, then add Tavily so it can search the web. Each step ends with a check, so you know it worked before you move on.

You need two free accounts before you start. One at [OpenRouter](https://openrouter.ai), which gives you a single API key for many models. One at [Tavily](https://app.tavily.com/), which gives the agent web search. The free tiers are enough to follow along.

## Step 1: Install Pi

The official installer is the easy route. It pins its own dependencies, so you do not have to think about your Node version:

```bash
curl -fsSL https://pi.dev/install.sh | sh
```

If you already manage Node yourself and prefer npm, that works too. Pi needs Node.js 22.19 or newer on this route:

```bash
npm install -g --ignore-scripts @earendil-works/pi-coding-agent
```

There is also a Nix route, `nix profile install github:earendil-works/pi`, if that is how you install tools. Pick one route and stay with it, because the update command differs. Installer users update with `pi update`. npm users update with `npm update -g @earendil-works/pi-coding-agent`. Nix users update with `nix profile upgrade pi`.

Check the install:

```bash
pi --version
pi --help
```

If you get `pi: command not found`, your shell cannot see the install folder. Open a new terminal window first. If it still fails, run the installer again and read its last lines, which tell you where it put the binary.

## Step 2: Know where Pi keeps its files

Everything Pi needs lives in one folder, `~/.pi/agent/`. You will touch three files in this post:

```text
~/.pi/agent/
├── auth.json       # your provider credentials
├── settings.json   # your default model and thinking level
├── mcp.json        # your MCP servers, added in Step 5
└── sessions/       # one transcript file per conversation
```

A session is one conversation with the agent. Pi saves it as a `.jsonl` file under `sessions/`, and the file only grows. You can resume a session later or export it to HTML, which Step 6 covers.

## Step 3: Connect OpenRouter

Create an API key in your OpenRouter account, then put it in your shell profile. macOS uses zsh by default, so the file is `~/.bashrc`:

```bash
# ~/.bashrc
export OPENROUTER_API_KEY="sk-or-v1-your-key"
```

Replace `sk-or-v1-your-key` with your real key, then reload the profile in your current terminal:

```bash
source ~/.bashrc
```

Check the key is set without printing it on screen:

```bash
[ -n "$OPENROUTER_API_KEY" ] && echo "key present (${#OPENROUTER_API_KEY} chars)"
```

You should see the character count of your key. If nothing prints, the export line is missing or the profile did not reload.

Now let Pi use the key:

```bash
pi auth login openrouter --api-key
```

You can also start Pi and type `/login openrouter` at its prompt. Either way, Pi saves the credential in `~/.pi/agent/auth.json`. OpenRouter has no browser sign-in flow, so it always asks for the API key itself. If you prefer, skip the login command and rely on the environment variable alone. Pi reads `OPENROUTER_API_KEY` directly, and that is the setup most people use in CI, where no stored credential should exist.

## Step 4: Pick a model and make it the default

Start Pi in any project folder:

```bash
pi
```

Type `/model` to open the model picker. With your key in place, Pi lists only the OpenRouter chat models your key can use, with context size, max output, and price for each. I use DeepSeek V4 Flash for everyday work because it is fast and cheap. Its model id looks like this:

```text
~deepseek/deepseek-v4-flash-latest
```

A fresh install often picks OpenRouter on its own. Pi looks for a provider with a working credential and a cached model list, and if only OpenRouter qualifies, it becomes the default with no config from you. That is convenient, but I like the default written down, so the same model loads every time. In the picker, select your model and press `Ctrl+S`. That saves it as the default for new sessions. Do the same in `/thinking` if you want a fixed thinking level at startup.

You can also write the default by hand in `~/.pi/agent/settings.json`:

```json
{
  "defaultProvider": "openrouter",
  "defaultModel": "~deepseek/deepseek-v4-flash-latest",
  "defaultThinkingLevel": "medium"
}
```

Two details are easy to miss. The saved default applies to new sessions only, so the session you are in keeps its current model. And if you switch models mid-session without `Ctrl+S`, Pi records that choice in the session file and restores it when you resume, separate from the default.

For a one-off run on a different model, pass it at launch instead of changing the default:

```bash
pi --model "~deepseek/deepseek-v4-flash-latest"
pi --model "sonnet:high"
```

The second form adds a reasoning level after the colon. Inside a session, you can check what is actually selected from any shell Pi runs:

```bash
echo "${PI_PROVIDER}/${PI_MODEL}"
```

Pi sets `PI_PROVIDER` and `PI_MODEL` for each command it runs, and they update live. Switch models and the next shell command already sees the new values.

## Step 5: Add Tavily web search

A coding agent with no web access answers from memory, and memory goes stale. MCP, the Model Context Protocol, is how Pi connects to outside tools. Tavily is the search tool I add first. It gives Pi live web search, page extraction, crawling, and a research mode.

Create a key at [app.tavily.com](https://app.tavily.com/) and export it the same way as the OpenRouter key:

```bash
# ~/.bashrc
export TAVILY_API_KEY="tvly-your-key"
```

Reload with `source ~/.bashrc`, then register Tavily's remote MCP server:

```bash
pi mcp add tavily --url https://mcp.tavily.com/mcp --bearer-token-env-var TAVILY_API_KEY
```

This is the route I recommend. Nothing runs on your Mac, and your key never lands in a config file. The command writes `~/.pi/agent/mcp.json`, and the file holds only a placeholder that Pi fills in from your environment when it connects:

```json
{
  "mcpServers": {
    "tavily": {
      "url": "https://mcp.tavily.com/mcp",
      "headers": {
        "Authorization": "Bearer ${TAVILY_API_KEY}"
      }
    }
  }
}
```

Check the connection:

```bash
pi mcp list
```

You want to see this:

```text
tavily: connected, 5 tools (global)
  https://mcp.tavily.com/mcp
  tools: tavily_search, tavily_extract, tavily_crawl, tavily_map, tavily_research
```

Inside a running session, `/mcp` shows the live state of each server. If you added Tavily while a session was already open, type `/reload` or start a new session. Pi binds its tool list when a session starts, so a server added mid-session is invisible until you reload.

From here the agent calls the tools itself when a task needs current information. `tavily_search` runs a live search with sources, `tavily_extract` reads one specific page, and `tavily_research` runs a deeper multi-query pass. A good first test is a question with a date in it, something the model cannot answer from memory alone. Watch it call `tavily_search` and cite what it found.

If you would rather run Tavily as a local process, Pi supports that too:

```bash
pi mcp add tavily --env TAVILY_API_KEY=paste-your-key-here -- npx -y tavily-mcp@latest
```

I do not use this route. It writes your real key into `mcp.json`. If you do use it, keep that file at the user level in `~/.pi/agent/`, never in a project's `.pi/mcp.json` where it can end up committed to a shared repo.

## Step 6: Sessions, export, and daily commands

Your conversations pile up under `~/.pi/agent/sessions/`, one folder per working directory. To turn a session into a readable page, export it:

```bash
pi --export ~/.pi/agent/sessions/<dir>/<file>.jsonl ~/chat-export.html
```

Inside a session, `/export` does the same thing. The result is a standalone HTML file you can open in any browser or send to someone. Uninstalling Pi does not delete the sessions folder, so your history survives a reinstall.

The commands I reach for most:

```bash
pi mcp list        # status and tools of every MCP server
pi mcp remove <name>
pi list            # installed extensions
pi install <source>
pi update          # update Pi and its extensions
```

And inside a session: `/help`, `/model`, `/mcp`, `/reload`, `/export`, `/login <provider>`, `/logout <provider>`.

One safety note on MCP. A user-level server in `~/.pi/agent/mcp.json` is available in every project you open. A project-level server in `.pi/mcp.json` loads only after you grant that folder project trust. That split is deliberate. Treat any MCP server as trusted code, because the agent will call its tools with your permissions.

## When something does not work

An empty model picker almost always means the launching shell has no key. Run `source ~/.bashrc`, then the `[ -n "$OPENROUTER_API_KEY" ]` check from Step 3, and start Pi again from that same terminal.

If Tavily will not connect, run `pi mcp list` and read the error it prints for that server. Then check `~/.pi/agent/mcp.log`, where Pi appends server logs. The common cause is the `${TAVILY_API_KEY}` placeholder resolving to nothing because the variable is not exported in the shell that launched Pi. Note that `pi mcp list` exits with code 1 when any entry is invalid or a server is down, even though it still prints each server's state. Exit code 1 alone does not mean the command failed to run.

If a new MCP server does not show up in an open session, that is the session binding from Step 5. `/reload` fixes it.

## References

- [Pi Agent master setup guide for macOS](https://github.com/robertluwang/hands-on-ai/blob/main/pi/pi-agent-setup-macos.md), the full reference this post follows, including the custom OpenRouter base URL option and the complete environment variable list.
- [OpenRouter](https://openrouter.ai) and [Tavily](https://app.tavily.com/) for the two API keys.
- [Model Context Protocol](https://modelcontextprotocol.io) for how MCP servers expose tools to an agent.

[![Buy Me A Coffee](https://cdn.buymeacoffee.com/buttons/v2/default-yellow.png)](https://buymeacoffee.com/robertluwang)
