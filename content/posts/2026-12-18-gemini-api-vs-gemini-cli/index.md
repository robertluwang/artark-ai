+++
date = '2026-12-18T12:03:36-05:00'
draft = false
title = 'gemini-api Is Not Gemini CLI'
tags = ['gemini', 'cli', 'ai-agents', 'google']

[params.cover]
  image = "banner.png"
  alt = "gemini-api Is Not Gemini CLI"
  relative = true
+++

Google now ships two terminal tools with names close enough to trip over: `gemini-api` and `gemini`. I kept seeing people talk past each other about them, so I went and read both project READMEs side by side. The short version is simple. One is a tool your agent calls. The other is an agent you talk to. Everything else follows from that.

## The one your agent calls: `gemini-api`

The [Gemini API CLI](https://github.com/google-gemini/gemini-api-cli) describes itself in one line: "Gemini models and managed agents for the agent you already use." That phrasing is the whole design. You keep working in Claude Code, Codex, Antigravity, Cursor, or whatever harness already holds your project context. When that agent needs something Gemini is good at, it shells out to `gemini-api`, gets a result, and keeps going.

It is a single Go binary with no dependencies to install alongside it, and it runs on macOS, Linux, and Windows. On macOS or Linux the install is one command:

```bash
curl -fsSL https://raw.githubusercontent.com/google-gemini/gemini-api-cli/main/scripts/install.sh | bash
```

Auth is a Gemini API key. You can save one to your OS keychain with `gemini-api auth login`, or just export `GEMINI_API_KEY` in the shell, CI job, or agent subprocess that will call it. That second route matters for scripts and pipelines, where there is no human around to click through a login.

The commands read like a menu of things a coding agent often cannot do well on its own. Generate or edit an image. Analyze a PDF, a recording, or a video. Transcribe audio to Markdown or SRT captions. Make a voiceover, a music track, or a short video. Or launch a managed agent, for example a background research run, and come back for the result later using the interaction ID it hands you.

The example in the README shows the shape of it:

```bash
gemini-api image "A friendly robot mascot for a developer tool" --out ./assets/
```

A prompt goes in, an image file lands in your project, and the CLI prints the file path. Your agent picks up that path and keeps building. Media goes straight to disk instead of being stuffed into a chat transcript, which keeps the host agent's context clean. Anyone who has watched a context window fill up with base64 has felt why that matters.

## Stateless is the point

The word Google keeps repeating is stateless. Each `gemini-api` invocation runs on its own. It holds no conversation history, makes no plan, and decides nothing about your project. Your agent supplies the context, picks the model, and chooses the next step.

That sounds like a limitation until you think about who the user is. The user is another agent, or a script. Agents are bad at guessing undocumented API shapes, and a wrong guess burns turns. So the binary describes itself: `--help` and `--usage` lay out the full command tree, `--schema` prints the request schema for commands that take a JSON body, and `--dry-run` validates your inputs and shows the resolved HTTP request with credentials redacted, without touching the network. Output can be plain text, structured JSON, or filtered inline with `--jq`.

There is also a bundled agent skill. Running `gemini-api install-skill` asks which agents to install it for, Antigravity, Claude Code, Codex, Cursor, and others, and whether it goes in the current project or globally. That is a small detail with a real payoff: the host agent learns when to reach for Gemini instead of improvising its own SDK script.

Two cautions belong here. The tool is in beta, open source under Apache 2.0, and Google warns that breaking changes can land between releases, so pinning a version in CI is sensible. And the API key is a developer key with its own billing. The README notes that the default model and the image, video, and music commands need a paid key, while the free tier has its own model to pass explicitly. This is not a subscription you already pay for quietly covering the calls.

## The one you talk to: `gemini`

[Gemini CLI](https://github.com/google-gemini/gemini-cli) is a different animal. It is an interactive terminal coding agent, a TypeScript project you install with npm or Homebrew:

```bash
npm install -g @google/gemini-cli
```

You start it, sign in, and hold a multi-turn session. It reads your codebase, plans the work, edits files, and runs commands itself. In other words, it occupies the same seat as Claude Code or Codex. You are the user, and it is the agent.

Its audience has narrowed, though. Since June 18, 2026, Gemini CLI no longer serves free individual accounts or Google AI Pro and Ultra subscribers. Google moved those users to Antigravity CLI, whose command is `agy`. Gemini CLI is now maintained for organizations on Gemini Code Assist Standard or Enterprise licenses, for Code Assist for GitHub on Google Cloud, plus legacy paid Gemini API or Vertex keys. The README says this plainly at the top, before the install instructions, which tells you how many people were still installing it expecting the old free tier.

So if you are an individual developer reading old blog posts about `gemini`, check the date on them. The tool still exists and still gets updates, but the account you probably have is pointed at Antigravity now.

## Side by side

| Aspect | Gemini API CLI (`gemini-api`) | Gemini CLI (`gemini`) |
|---|---|---|
| Type | Stateless API client, a tool | Interactive coding agent |
| Who plans the work | Your existing agent | Itself |
| Interaction | One-shot shell commands | Multi-turn session |
| Best for | Adding Gemini abilities to Claude Code, Codex, Antigravity, scripts, CI | Direct terminal coding under enterprise Code Assist |
| Auth | `GEMINI_API_KEY` or saved API key | Code Assist license, paid API key, or Vertex |
| Tech | Single Go binary | Node.js and TypeScript |
| Status | Beta, Apache 2.0 | Mature, Apache 2.0, enterprise focus |

The table makes the naming problem obvious. Both tools put Gemini in your terminal. Only one of them wants to be your coding agent.

## Which account gets you what

The account question trips people up because free, paid, and Google AI Pro are not three rungs of one ladder. They belong to different billing systems, and each tool listens to a different one.

| Account | `gemini-api` | `gemini` | Antigravity CLI (`agy`) |
|---|---|---|---|
| Free Google account, free API key | Yes, free-tier models within rate limits | No, Google sign-in ended June 18, 2026 | Yes, $0 plan with a weekly quota |
| Paid API key, billing enabled | Yes, full access, billed per token | Yes, legacy paid API or Vertex route | Can bill to your own API key |
| Google AI Pro, $19.99 a month in the US | No direct access, see the credits below | No, moved to Antigravity | Yes, higher quota, refreshed every five hours up to a weekly limit |

Start with free. A free API key from Google AI Studio works with `gemini-api` right away, no card needed, but only on the free-tier models and within their rate limits. The README is specific about this: on the free tier you pass `-m gemini-4-hydrogen` yourself, because the default model and the image, video, and music commands require a paid key. So the free route is fine for text calls and file analysis, and it stops where the media generation starts. One more free-tier term worth knowing: on unpaid use, Google may use your prompts and responses to improve its products. On the paid tier it does not.

A paid API key means billing is enabled on the Google Cloud project behind the key. That unlocks the default model, the media commands, and higher rate limits for `gemini-api`, all billed per token or per generated asset. The same paid key is also one of the remaining ways to run `gemini` as an individual, since the README keeps legacy paid API and Vertex keys working. New prepaid accounts generally start with a $5 minimum top-up, and when the balance hits zero, the keys stop until you add more.

Google AI Pro is the confusing one. The subscription buys you Google's own products: the Gemini app, higher AI Studio web limits, and Antigravity with a much larger quota than the free plan. It does not turn into an API key, and it does not raise your API rate limits. Direct API use is billed and managed separately, so `gemini-api` still wants a key from AI Studio, and signing in to `gemini` with a Pro account gets you nowhere since the June 2026 cutoff.

There is one bridge between the two worlds. Google AI Pro includes $10 a month in Google Cloud credits through the Google Developer Program, and those credits can pay for Gemini API usage. They are not automatic. You claim them in AI Studio, attach them to a billing account, and a prepaid account still needs that first $5 balance before the credits activate. Each month's grant lasts 12 months. So a Pro subscriber who wants `gemini-api` ends up with both: the subscription for Antigravity, and a paid API key partly funded by the monthly credit.

The practical summary is short. Free account: Antigravity CLI for talking to an agent, free-tier `gemini-api` for text calls from your own agent. Paid API key: everything `gemini-api` can do, plus `gemini` if you still want it, billed by usage. Google AI Pro: Antigravity at a higher quota, and $10 a month toward the API key you still have to set up yourself.

## Why people are excited about the small one

The interesting reaction I saw to `gemini-api` was not "finally, another agent." It was relief at not having to switch. If your day already runs inside Antigravity or Claude Code, leaving that session to open a different app for one image, one long PDF, or one research task costs you the context you built up. A shell command costs almost nothing. The host agent stays in charge, Gemini handles the one job it was called for, and the result comes back as a file path or an ID.

That division of labor feels like where agent tooling is heading anyway. The harness you trust holds the plan and the project state. Specialized models and services get called in as tools, the same way the agent already calls `git`, a test runner, or a linter. A CLI with dry-run validation, schemas, and JSON output is built for exactly that caller.

My own rule after reading both READMEs is easy to remember. If I want to talk to a Gemini coding agent in the terminal, that is `gemini` for enterprise Code Assist, or Antigravity CLI for an individual account. If I want the agent I already use to borrow Gemini for a specific task, that is `gemini-api`, an API key, and one shell command.

[![Buy Me A Coffee](https://cdn.buymeacoffee.com/buttons/v2/default-yellow.png)](https://buymeacoffee.com/robertluwang)
