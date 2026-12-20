+++
date = '2026-12-19T21:49:42-05:00'
draft = false
title = 'DeepSeek V4 Flash in Claude Code and Codex on WSL2: Every Error on the Way'
tags = ['claude-code', 'codex', 'deepseek', 'openrouter', 'wsl2']

[params.cover]
  image = "banner.jpg"
  alt = "DeepSeek V4 Flash in Claude Code and Codex on WSL2: Every Error on the Way"
  relative = true
+++

I typed `hello` into Claude Code on WSL2 and got a 400 error. A few hours later I typed a weather question into Codex on the same machine and got a confident answer in about a second, with the wrong time, the wrong wind, and no sources. Those two failures look unrelated. They were the same problem from opposite ends: neither harness was actually running the model and tools I thought it was running.

By evening both ran the same paid model, `deepseek/deepseek-v4-flash` through OpenRouter, with Tavily for web search. This is the master guide I wish I had at the start, dead ends included, because that is where the useful information was.

## The setup

Everything runs inside WSL2. Claude Code is 2.1.353, a native install, so my first fix attempt, `npm install -g @anthropic-ai/claude-code`, updated a binary I was not running. Native installs update with `claude update`. Codex is 0.179.0. Both talk to OpenRouter, Claude Code through the Anthropic-compatible endpoint, Codex through the Responses endpoint, and web access goes through Tavily skills in both harnesses.

## Claude Code: the free model that did not exist

The first error said the model was unavailable for free and suggested a paid slug instead. The cause was sitting in `~/.claude/settings.json`, which pinned the model to `nvidia/nemotron-3-super-120b-a12b:free`. That slug does not exist. The paid version exists, the free one does not, and the settings file re-applied the dead slug on every launch, which is why upgrading and swapping models inside the session changed nothing.

There is no `~/.claude/config.json`. Preferences live in `~/.claude/settings.json`; `~/.claude.json` is state Claude Code manages itself, and project-level `.claude/settings.json` files layer on top.

The second error, `DEGRADED function cannot be invoked` on the 550B Nemotron free slug, was upstream provider trouble; that slug exists and advertises tools. I verified it from OpenRouter's catalog, the only reliable source for which free models support tools:

```bash
curl -sS https://openrouter.ai/api/v1/models -o or_models.json
```

`tools` in each entry's `supported_parameters` is the signal. That day: 479 models, 18 free, 15 with tool calling. The free tier changes often, so query the API instead of trusting any list.

I picked `z-ai/glm-5.3:free` for its 1M context. It launched with a warning that the model "isn't recognized" and context was assumed to be 1M tokens. That warning is cosmetic, but it has a proper fix. Claude Code has a `modelPicker` setting where `behavesAs` maps an unknown slug onto a catalog model it knows, context window included:

```json
"modelPicker": {
  "options": [{
    "model": "z-ai/glm-5.3:free",
    "label": "GLM 5.3 (free)",
    "behavesAs": "claude-sonnet-5[1m]"
  }]
}
```

The banner went clean, then the first real prompt hit `429 Provider returned error`. My quota was untouched, 1000 free requests a day and none used; the upstream free endpoint was throttling. Claude Code fires several requests per turn, so a saturated endpoint hurts an agent far more than a chat window.

I probed the remaining free candidates with real tool-calling requests. Only `recursive/flint-v1.1:free` answered fast and named the tool correctly; one rival invented a tool name, the rest returned 429 or 503. Flint it was, with `behavesAs` and `autoCompactWindow` adjusted to its real 256K context. Those three values move together or not at all.

Flint worked. It also took over three minutes to answer a weather question, geolocated a Tailscale CGNAT address that cannot be geolocated, and finally reported Toronto at 32°F (26°C). 32°F is 0°C. A model that fabricates unit conversions will fabricate numbers elsewhere, and that was the end of free models for me. Two instruction fixes came out of that episode and stayed: never geolocate by IP on this machine, and quote source numbers verbatim instead of converting them unasked.

My account also had `free_model_training_disabled` set to false, so free-model prompts may train provider models. Pointing that at source code to save a fraction of a cent is a bad trade.

## Why DeepSeek V4 Flash, and why not V4.1

The model I landed on is `deepseek/deepseek-v4-flash`, paid. I checked the pricing in the live catalog before writing this: $0.09 per million input tokens, $0.18 per million output, 1,048,576 tokens of context, with tool calling and parallel tool calls both supported. Cache reads cost $0.018 per million.

The V4.1 variant looks cheaper until you read both numbers. V4.1 Flash is $0.05 in and $0.48 out. An agent harness emits long responses and tool arguments, so output dominates the bill, and V4 Flash at $0.18 out is the better value. The names are close enough to confuse, and I did confuse them at first. They are different SKUs.

Caching needed a second test. My first, an Anthropic-style `cache_control` breakpoint checked after two seconds, showed no cache read and was simply a bad test: DeepSeek caching is automatic prefix caching that warms asynchronously. A clean test showed repeat calls reading almost the whole prefix from cache on the Claude Code endpoint, and Codex rollouts showed 72 to 92 percent of input cached. Same model, same caching, both harnesses, as long as the prefix stays byte-stable.

## Final Claude Code config

Environment first. Claude Code reaches OpenRouter through the Anthropic-compatible base URL, authenticated with a token variable:

```bash
export ANTHROPIC_BASE_URL="https://openrouter.ai/api"
export ANTHROPIC_AUTH_TOKEN="<your OpenRouter key>"
```

My `.bashrc` also exported an empty `ANTHROPIC_API_KEY=""`, a landmine next to a real auth token. That line is commented out now.

Then `~/.claude/settings.json`:

```json
{
  "model": "deepseek/deepseek-v4-flash",
  "theme": "dark",
  "autoCompactWindow": 1048576,
  "modelPicker": {
    "options": [{
      "model": "deepseek/deepseek-v4-flash",
      "label": "DeepSeek V4 Flash (paid)",
      "description": "OpenRouter - 1M context, tools + parallel tool calls",
      "behavesAs": "claude-sonnet-5[1m]"
    }]
  },
  "permissions": {
    "deny": ["web_search", "web_fetch"]
  }
}
```

The deny block is deliberate: Anthropic's built-in web tools execute on Anthropic's API, so a third-party model behind OpenRouter cannot use them properly. Tavily skills do the web work instead. I smoke-tested the exact `/v1/messages` endpoint with a tool call before trusting it, and `claude -p "Reply ok"` is still my quick regression test.

## Codex: fast, confident, and not searching

Codex looked healthy and answered weather and news in about a second. The answers were invented: `~/.codex/models.json` declared zero tools for every model, web search was commented out, and the transcript showed no tool calls. Speed was the tell. An agent that answers a news question in one second did not go and read the news.

The bigger surprise came when I asked which model was really running, since DeepSeek V4 Flash was not on the free list and nothing had complained. The answer was in the billing. My OpenRouter usage moved by $0.0155 during the Codex session while Claude Code on a free model spent nothing, and Codex's own logs showed successful paid requests to the Responses endpoint. No `:free` suffix means no free-tier check, so OpenRouter happily served the paid model against my credit balance. Codex had been paid all along. It was the tooling that was missing, not the model.

Cleaning up `~/.codex/config.toml` removed three blocks Codex silently ignored at startup, including a defaults block whose context window never applied. Roughly a third of the file was decoration. `codex doctor` surfaces this; the target state is boring, config loaded with zero warnings. `models.json` also claimed a 128,000-token window for a 1M model, so Codex would compact eight times earlier than necessary. I corrected every entry from the catalog.

Codex does not read `CLAUDE.md` either. It reads `~/.codex/AGENTS.md`, which did not exist, so none of my date, source, or numeric rules applied to it. Creating that file was half the fix.

## The sandbox, the daemon, and the wrong switch

Three Codex problems only showed up under real tests.

First, the sandbox. A stock question produced a correct table, but the logs showed `tvly` had died on DNS and the model silently fell back to OpenRouter's server-side search. Codex 0.179.0 runs shell commands with restricted network. The fix is a permission profile that inherits the workspace sandbox and enables network:

```toml
default_permissions = "workspace-net"

[permissions.workspace-net]
extends = ":workspace"

[permissions.workspace-net.network]
enabled = true
```

`default_permissions` must sit with the top-level keys. My first attempt put it after a table, TOML scoped it into that table, and nothing changed.

Second, the search switch. OpenRouter's server-side search costs about $0.007 per request. My Tavily plan is the free Researcher tier, 1,000 credits a month, one credit per basic search, so Tavily is free until I search a lot more than I do. I wanted the paid fallback off. The obvious setting, `[tools.web_search] enabled = false`, did nothing, because this Codex version ignores that legacy block. The real control is a top-level key:

```toml
web_search = "disabled"
```

Third, the daemon. Codex is a TUI client plus a long-lived app-server daemon, and `/exit` only closes the client. The daemon kept serving the old config to every new session, which is why a config change appeared to have no effect twice in one evening. The fix is `codex app-server daemon restart`, then relaunch the TUI once.

The Tavily skills held a trap too. All fourteen files, seven per harness, told the model to run a `curl` install script if `tvly` was not on PATH. The sandbox shell lacked `~/.local/bin` on PATH, so Codex tried to install software that was already installed, and I approved it before thinking. The skills now say to prepend the PATH. Revoking that always-allow approval in the TUI is still mine to click, since it lives in no config file I can edit.

## Instruction files that do not grow forever

At one point I had separate rule blocks for weather, news, and markets. Am I supposed to write a note for every future use case? No. The instruction files now carry durable policy only: fresh data in any domain comes from a tool call in the current session, every item carries a date and a named source, numbers are quoted as printed. Tool options like `--topic news` and `--topic finance` live in the Tavily skill docs, loaded only when Tavily is used. A new domain needs no edit.

## Troubleshooting, in the order I hit things

`400 This model is unavailable for free` means the slug has a `:free` suffix that does not exist, or the model left the free tier. Check the catalog API, and check whether a settings file is pinning the slug.

`DEGRADED function cannot be invoked` and `429 Provider returned error` on a free model usually mean the upstream endpoint is saturated. Your quota can be untouched while this happens. Probe another model with a real tool call, or pay for the model.

A model that "isn't recognized" is a metadata gap, not a failure. Map it with `modelPicker.behavesAs` and set `autoCompactWindow` to the real context size.

Answers with no tool calls and no citations mean the harness never left the model. Check the tool declarations, check whether web search is enabled, and check the billing delta if you want proof of which model actually ran.

`Failed to resolve 'api.tavily.com'` inside Codex means the sandbox network is restricted, even when the same command works in your shell. Add the network permission profile.

A config change that does nothing means one of three things: the key is legacy and ignored, the key landed inside the wrong TOML table, or the app-server daemon is still serving the old config. `codex doctor` catches the first two. Restart the daemon for the third.

`502 Model call failed` on a paid model is an upstream provider hiccup. It happened to me once, a fresh session worked at the same moment, and failed attempts are not billed. Cancel the retry loop and resend before changing any config.

## Where it landed

Both harnesses now run `deepseek/deepseek-v4-flash` with a 1M context window, working tool calls, prefix caching, and Tavily as the only web path. A typical turn costs a few tenths of a cent. The final verification was a stock forecast question in each harness, checked against the session logs: visible `tvly` calls, dated sources, no server-side search charges.

The caveats are short. This is paid, not free, and the free route cost an evening of 429s and invented temperatures. The model still inherits errors from stale retrieved pages, so dated citations matter more, not less.

The lesson I would underline is not about DeepSeek. It is that an agent harness can look configured while running something else entirely: a dead slug, a paid model you thought was free, a config block that is silently ignored, a daemon serving yesterday's settings. The fixes were all small. Finding them meant checking the catalog, the billing, the doctor output, and the rollout logs instead of believing the banner.

[![Buy Me A Coffee](https://cdn.buymeacoffee.com/buttons/v2/default-yellow.png)](https://buymeacoffee.com/robertluwang)
