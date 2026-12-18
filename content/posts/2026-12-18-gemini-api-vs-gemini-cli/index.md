+++
date = '2026-12-18T12:03:36-05:00'
draft = true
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

## Why people are excited about the small one

The interesting reaction I saw to `gemini-api` was not "finally, another agent." It was relief at not having to switch. If your day already runs inside Antigravity or Claude Code, leaving that session to open a different app for one image, one long PDF, or one research task costs you the context you built up. A shell command costs almost nothing. The host agent stays in charge, Gemini handles the one job it was called for, and the result comes back as a file path or an ID.

That division of labor feels like where agent tooling is heading anyway. The harness you trust holds the plan and the project state. Specialized models and services get called in as tools, the same way the agent already calls `git`, a test runner, or a linter. A CLI with dry-run validation, schemas, and JSON output is built for exactly that caller.

My own rule after reading both READMEs is easy to remember. If I want to talk to a Gemini coding agent in the terminal, that is `gemini` for enterprise Code Assist, or Antigravity CLI for an individual account. If I want the agent I already use to borrow Gemini for a specific task, that is `gemini-api`, an API key, and one shell command.

[![Buy Me A Coffee](https://cdn.buymeacoffee.com/buttons/v2/default-yellow.png)](https://buymeacoffee.com/robertluwang)
