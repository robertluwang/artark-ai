+++
date = '2026-12-21T10:55:06-05:00'
draft = false
title = 'My Free DSH Setup Billed Me $3.99: Fixing Web Search on Windows'
tags = ['deepseek', 'windows', 'openrouter', 'tavily', 'free-models']

[params.cover]
  image = "banner.jpg"
  alt = "My Free DSH Setup Billed Me $3.99: Fixing Web Search on Windows"
  relative = true
+++

Two days ago I closed my [Windows 11 DSH setup post](https://robertluwang.github.io/artark-ai/posts/2026-12-19-deepseek-harness-dsh-windows-11-tui/) with a happy sentence about a free model, keyless Tavily search, and zero API credits. Then I looked at my OpenRouter activity log and found a $3.99 charge from one day of use. Every model row was free. The money went somewhere else, and tracking it down changed how I configure search in DeepSeek Harness. This post is the corrected setup: DSH `0.3.0-rc.4` on Windows 11, `@xmoon76/dsh-pi-tui` `0.7.0`, `dsh-web-search-plugin` `0.8.1-rc.2`, the desktop app and the terminal UI both running on `openrouter/free`, with web search pinned to my own Tavily free plan and a capped OpenRouter key standing guard. The full working notes live in my [hands-on-ai guide](https://github.com/robertluwang/hands-on-ai/blob/main/dsh/dsh-desktop-free-llm-free-search.md). What follows is the shorter version I wish I had read first.

## The free model was free. The search was not.

The activity log told the story in pairs. A model row at `$0.00` with finish reason `tool_calls`, then a second row with a globe icon costing $0.05 to $0.07. Opening one of those rows showed the split plainly: subtotal `0.00`, web search `0.07`, engine "Exa, 50 results", app "DeepSeek Harness". So the tokens cost nothing and OpenRouter's own web search server tool billed per search on top. Their documented Exa pricing is $0.007 per request for up to 10 results, plus $0.001 per additional result, which is how a single search reaches seven cents when it pulls 50 results.

I still cannot say exactly how DSH attached that tool to the request, and I am not going to pretend otherwise. What I can say is what happened after I pinned Tavily as the search provider in both clients: test searches produced only `$0.00` rows, no globe icon, no web search line. That before-and-after is the evidence this setup rests on.

The trap has a name in the settings. DSH's web search provider defaults to Automatic. DeepSeek models then use DeepSeek's server-side search, and every other model, including `openrouter/free`, falls through to a billed search API. Leaving that setting on Automatic is the whole mistake. The second wrong assumption in my earlier post was keyless Tavily. In DSH, keyless Tavily does not work. The mode that works is keyed mode with your own Tavily key on the free plan, which carries 1,000 credits a month. That is still free for my usage, but it is a real key with a real quota, not magic.

## Profiles are separate, credentials are shared

One concept explains most of the confusion. Each DSH client gets its own profile folder under `%USERPROFILE%\.dsh\profiles\`: `desktop` for the desktop app, `web` for the web UI, `pi-tui` for the terminal UI. Plugins and settings are per profile, so installing the search plugin once does nothing for the other clients. My earlier post installed it into `web` and called the desktop done. The desktop app reads the `desktop` profile, and that profile had no plugin at all.

Credentials are the opposite. `%USERPROFILE%\.dsh\.credentials.yaml` is shared by every profile, with keys stored as named references such as `OPENROUTER_API_KEY` and `TAVILY_API_KEY`. Configure the keys once in the desktop app and the TUI can read the same references, as long as its config points at them. That last clause matters, and it comes back below.

## Step one: a dedicated key with a hard cap

Before touching DSH settings, I made a separate OpenRouter key named `dsh` with a credit limit of $1 to $2. Other tools keep their own keys. The name shows up in activity rows, which makes later checks easy, and the cap bounds the damage if some other billed tool sneaks into a request. OpenRouter checks the remaining limit before each paid web search call, and once it is used up, further searches return `key_limit_reached` instead of quietly spending.

One gotcha cost me a confused minute. A key limit counts lifetime usage unless the key has a reset period. A key that already spent more than its new limit shows `$0 remaining` and looks broken. Give such a key a daily reset, or raise the limit. I check the key from a terminal whenever I want the numbers:

```cmd
curl -s https://openrouter.ai/api/v1/key -H "Authorization: Bearer %OPENROUTER_API_KEY%"
```

The fields I look at are `usage_daily`, `limit_remaining`, and `limit_reset`. Healthy means daily usage at or near zero.

## Step two: the desktop app

In DSH Desktop, under Settings and then Models, I added OpenRouter with the capped `dsh` key, added the model slug `openrouter/free`, and set it as the default. That slug is OpenRouter's free router. It picks a currently available free model per request, so the actual model changes between calls. I have seen ScaleDown and NVIDIA Nemotron rows under it. DSH writes the key into the shared credentials as `OPENROUTER_API_KEY` and the model into `profiles\desktop\cordis.patch.yml`.

Then the search plugin, installed into the correct profile this time:

```cmd
dsh plugin --profile desktop add dsh-web-search-plugin
```

I confirmed `dsh-web-search-plugin` appears in the dependencies of `%USERPROFILE%\.dsh\profiles\desktop\package.json`, then fully quit and restarted the desktop app. After that, Settings and then Web search & fetch shows the plugin's card instead of the built-in page. There I set the web search provider to Tavily, set auth mode to API key explicitly, because pasting a key does not switch the mode by itself, pasted my Tavily key, and left the credential reference as `TAVILY_API_KEY`. Search depth stays on Basic to spend fewer credits, topic is General or News depending on what I mostly ask, and the web fetch provider is local fetch, which is free and has no JavaScript or PDF support. Save, and both provider fields should carry an Overridden badge.

The result in `profiles\desktop\cordis.patch.yml` looks like this:

```yaml
- id: dsh-web-search-plugin
  name: dsh-web-search-plugin
  config:
    provider: tavily
    tavilyMode: keyed
    tavilyApiKey: ""
- id: web
  name: "@deepseek-ai/dsh-web"
  config:
    fetchProvider: http
    searchProvider: dsh-web-search
```

The empty `tavilyApiKey` is correct. The real key lives in the credential store under `TAVILY_API_KEY`, and the config only points at it.

Verification is a fresh session and one question, "what is news today?" The Trajectory tab should show a `web_search` call and a result starting with "External web content follows". Then OpenRouter Activity: the row reads `$0.00`, no globe icon, no web search line, and the API key name is `dsh`. The Tavily quota bar in the DSH card moves by about one credit. All four checks together mean the desktop side is actually free, not just configured to look free.

## Step three: the terminal UI, by hand

The TUI is the `pi-tui` profile, and the plugin's settings card does not appear there. The Plugins screen says "Client: not opted in", so the TUI gets configured by editing one file. First the plugin goes into that profile too:

```cmd
dsh plugin --profile pi-tui add dsh-web-search-plugin
```

Then I back up `profiles\pi-tui\cordis.patch.yml` before touching it:

```cmd
copy "%USERPROFILE%\.dsh\profiles\pi-tui\cordis.patch.yml" "%USERPROFILE%\.dsh\profiles\pi-tui\cordis.patch.yml.bak"
```

Two edits follow. In the existing `llm-pi-ai` entry, `openrouter: {}` becomes a block that names the shared key reference:

```yaml
- id: llm-pi-ai
  name: "@deepseek-ai/dsh-llm-pi-ai"
  config:
    providers:
      openrouter:
        apiKeyEnv: OPENROUTER_API_KEY
```

Without that line the TUI falls back to a stored record that may hold an old key, which is exactly the kind of stale credential that makes activity rows show the wrong key name. With `apiKeyEnv` set, rotating the key later means updating it once in the desktop app, and the TUI follows.

The second edit appends the same two entries the desktop profile got, with one addition. I set `tavilyTopic: news` in the TUI because most of my terminal questions are about recent events, and the general topic returned stale results for vague queries. The desktop card has the same choice as a dropdown. Everything else in the file stays untouched.

## The host only reads config when it starts

Here is the part that wasted the most time. `dsh-tui` is a thin client. The real work runs in a background `node.exe` host for the `pi-tui` profile, and that host reads `cordis.patch.yml` only when it starts. Closing and reopening `dsh-tui` does not restart it. So I would edit the config, relaunch the TUI, ask a question, and get told there is no web search tool, while staring at a correct config file.

The fix is a small restart script next to `dsh-tui.cmd` in the DSH runtime `cli\bin` folder, which is already on my PATH. `dsh-tui-restart -ListOnly` shows the `pi-tui` host and client processes and stops nothing. Plain `dsh-tui-restart` stops them. `dsh-tui-restart -Start` stops them and launches `dsh-tui` again from the current folder, which is my normal flow after a config edit. The script only stops `node.exe` processes whose command line contains `.dsh\profiles\pi-tui`, so the desktop app and unrelated Node processes are untouched. The full PowerShell source is in the guide. Two warnings from experience: `wmic` no longer exists on current Windows 11, so process hunting goes through `Get-CimInstance Win32_Process`, and anything stored inside the DSH installation folder can vanish in a reinstall or update, so I keep copies of the script in my notes repo.

After a restart, the test mirrors the desktop one. Run `dsh-tui` from a real project folder, never from `C:\`, which fails with an `EPERM` mkdir error and also makes a poor sandbox boundary. Ask the news question, look for the `web_search x1` activity line, then confirm `$0.00` with no globe in OpenRouter and about one credit spent in Tavily.

## Two failures that look identical

The troubleshooting table in the guide is long, but two entries earned their place. When the model says it has no web search tool, the config or the host is at fault: restart the host, and confirm both appended entries are really in `pi-tui\cordis.patch.yml`. When the tool is registered and the model still says it cannot browse, that is model behavior. The free router sometimes lands on a free model that ignores tools. The session file separates the two cases, since `tool:web_search` being present means the config is fine. For the second case I resend with an explicit instruction to use the `web_search` tool, or retry and let the router pick another model. If it keeps happening, I pin a free model that handled tool calls before, using `/model` and its exact `:free` slug.

The rest of the table is smaller stuff. Search failing right after pasting the Tavily key usually means auth mode never got set to API key. The desktop search page offering only DeepSeek providers means the plugin is missing from the `desktop` profile. Globe rows reappearing in OpenRouter mean search is going through the billed server tool again, and the right move is to stop that session and check the settings before asking anything else.

## Keeping it free, and keeping keys safe

My ongoing checks fit in one glance a week. OpenRouter Activity for globe rows or non-zero cost on the `dsh` key, Tavily usage against the 1,000 monthly credits, and the key cap still set. After rotating either key, the desktop app gets the new value and the TUI host gets a restart. Before upgrading DSH I note the three version numbers, because the TUI package version has to match DSH, and after upgrading I confirm the plugin still loads in both profiles and my restart script still exists.

One security note deserves plain words. `.credentials.yaml` stores keys in plain text under `refs:`. I do not print that file in shared terminals, paste it into chats, or commit the `.dsh` folder anywhere. A filter matching `refs:` prints full keys, which is an easy accident in a screenshot. If a key does get exposed, rotation is delete, recreate, re-enter, restart the host.

So the corrected claim is narrower than the one I published two days ago. The model is free through the router. Search is free through my own Tavily key on its free plan, pinned in both profiles, never left on Automatic. And a $1 to $2 cap on a dedicated key means the next surprise, whatever it is, stops early and shows up in a log I actually read. That is a setup I can defend, because this time I checked the bill.

[![Buy Me A Coffee](https://cdn.buymeacoffee.com/buttons/v2/default-yellow.png)](https://buymeacoffee.com/robertluwang)
