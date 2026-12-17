+++
date = '2026-12-17T15:52:14-05:00'
draft = false
title = 'How to Install DeepSeek Harness (DSH) on macOS 13 and Set It Up for Free'
tags = ['deepseek', 'macos', 'openrouter', 'ai-agents', 'free-models']

[params.cover]
  image = "banner.png"
  alt = "How to Install DeepSeek Harness (DSH) on macOS 13 and Set It Up for Free"
  relative = true
+++

macOS 13 is where a lot of perfectly good Macs now live, including Intel MacBook Pros that still have years of work in them. Getting DeepSeek Harness, or DSH, running on one of those machines takes a little care. The installer you pick depends on your chip, and the default model and search options both point at a funded DeepSeek account. With the right pairing, the whole setup runs at $0 in API credits: DSH itself, a free model through OpenRouter, and a keyless web search plugin. Computer Use can come along too, with a compatibility caveat I will get to below. This is the complete setup, from installation to a live web search test. My working notes for it live in my [hands-on-ai](https://github.com/robertluwang/hands-on-ai/blob/main/dsh/How%20to%20Install%20DeepSeek%20Harness%20(DSH)%20on%20macOS%2013%20and%20Set%20It%20Up%20for%20Free.md) repo.

## Step 1: Pick the right installer for macOS 13

First, check your chip. Click the Apple menu, then About This Mac. That one detail decides which build you want.

On Apple Silicon, meaning M1, M2, M3, or M4, the official DeepSeek Harness Desktop DMG targets macOS 13 or later on `arm64`. Open the DMG, drag DeepSeek Harness into Applications, and launch it. If Gatekeeper blocks the first launch, go to System Settings, then Privacy & Security, and choose Open Anyway.

Intel is the awkward case. DeepSeek's official desktop build is Apple Silicon only, so an Intel Mac with a Core i5 or i7 needs another route. One option is a community Intel desktop build, such as DSH Next or the signed and notarized `dsh-desktop` Intel x64 DMG. That gives you a native macOS app with built-in plugin management, which makes the later steps easier. The other option is the local Web UI through Node.js. Install Node.js 24, version `v24.22.3` or later, open Terminal, and run:

```bash
npx @deepseek-ai/dsh web
```

That launches DSH locally in your browser at `http://127.0.0.1:3080`. Everything after this step works in either interface, with small differences in where you click to install a plugin.

One small thing that can save some confusion: if the app launches in Chinese, click More (⋯) in the bottom left, go to Settings, then General, then Language, and switch to English.

## Step 2: Connect a free model through OpenRouter

DSH's built-in DeepSeek login and API key options require a funded DeepSeek Platform balance. That is fine if you already pay for DeepSeek, and it defeats the purpose here. OpenRouter's free model tier is the zero-cost alternative, and DSH can talk to it directly.

Sign in at [openrouter.ai](https://openrouter.ai) and create a free API key under Settings, then Keys. The key starts with `sk-or-`. Back in DSH, open Settings, then Models, then Providers, and select OpenRouter. Paste the key and save it. Then set your model ID to `openrouter/free`. That ID routes to whatever free model OpenRouter currently offers, so you do not have to chase individual model names as the free catalog changes. A specific `:free` model from the catalog works too, if you prefer a known model over the router.

If the OpenRouter API key field ever appears greyed out as read-only, add OpenRouter as a custom OpenAI-compatible provider instead, with the base URL `https://openrouter.ai/api/v1`, and put the same key there. The result is identical from the model's point of view.

Before going further, run a plain connection test. Create an empty folder named `dsh-test`, select it as your workspace, start a new session, and send a message that asks for a reply of "Connected" and tells the agent not to edit files or run commands. If that exact reply comes back, your free model pipeline is live, and any problem later belongs to a plugin rather than the model connection.

## Step 3: Add free web search with modsearch

A free model on its own has no live internet access. Ask `openrouter/free` for today's stock prices or this morning's news and it will tell you it cannot browse. DSH's default built-in search provider, `web-search-deepseek`, solves that with a paid DeepSeek key, which again breaks the $0 budget.

The fix I use is `@liustack/modsearch`. It needs no signup, no API key, and no credit card. By default it draws on Firecrawl's keyless tier, which gives 1,000 free credits a month, with automatic failover to Keenable and You.com, both keyless, if a limit is hit. It plugs into DSH's native `web_search` tool, so citation cards still appear in the UI, and it adds a `read_page` tool for reading JavaScript-rendered pages and pulling focused digests from a URL.

In the desktop app, open Plugins, choose Add plugin, type `@liustack/modsearch`, and install it. Type the package name itself rather than pasting a GitHub URL. From the CLI, for the Web UI setup, the command is:

```bash
npx -y @deepseek-ai/dsh plugin --profile web add @liustack/modsearch@5.10.17
```

Pinning the version in that command is deliberate. A guide like this one should install the version it was written against, and you can upgrade later with your eyes open.

## Step 4: Turn on Computer Use, carefully

DSH also ships a built-in Computer Use plugin. It lets the agent inspect desktop app windows, read what is on screen, and take actions inside apps you approve. It is off by default, and the permissions are layered, which is how it should be for something that can see your screen.

To enable it, open Plugins in the sidebar, look under Built-in plugin settings, and switch on Computer use. Then open the Computer use plugin page and click Request permission for both Screen Recording and Accessibility. In System Settings, under Privacy & Security, enable the DSH Computer Use helper in both lists. If the helper is not listed automatically, drag it into the list. Return to the plugin page in DSH and confirm both permissions show Allowed.

Leave one switch alone for now: Allow requests to use the system mouse and keyboard. DSH simulates clicks and keystrokes in the background whenever possible, so direct control of your actual mouse and keyboard is only worth enabling when a specific app refuses to work any other way.

Here is the compatibility caveat. DeepSeek's official documentation lists macOS 14 or later as the supported requirement for the native Computer Use helper. On macOS 13 you can still enable the plugin and grant both permissions, and it can work, though behavior varies with the desktop build you run, such as DSH Next, and with the app being inspected. Treat it as a bonus on Ventura rather than a guarantee. Screenshot inspection also works best with an image-capable model, which the free router may or may not hand you on a given day.

For a first test, start a new session and ask DSH to check the free space on your hard disk. The first time it tries to interact with an app, it prompts for per-app approval. Review the app name, click Allow, and use the remember-my-choice option only for apps you are comfortable approving permanently.

## Step 5: Verify the whole setup together

Plugin installs take effect in new sessions, so always start a fresh chat after installing one. Open a new session inside your `dsh-test` workspace and run two tests.

For web search, ask DSH to search the web for today's S&P 500 level and cite its sources. You should see a `web_search` tool call go through `@liustack/modsearch`, live results come back, and the answer arrive grounded in those results with clickable citations. That single test covers the model, the search plugin, and the citation UI at once.

For Computer Use, repeat the disk space request from the new session. With the permissions already granted and the app approval remembered, it should go straight to the answer.

That is the full stack: `openrouter/free` for the model, `@liustack/modsearch` for live search with citations, and Computer Use for the desktop, all running on macOS 13 with $0 in API or search fees. The honest limits are worth stating plainly. Free model routing changes over time, free search credits have a monthly ceiling, and the Computer Use helper officially wants macOS 14. None of that stops an older Mac from running a capable agent today, and when a free tier shifts, the pieces here are easy to swap one at a time.

[![Buy Me A Coffee](https://cdn.buymeacoffee.com/buttons/v2/default-yellow.png)](https://buymeacoffee.com/robertluwang)
