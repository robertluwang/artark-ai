+++
date = '2026-12-17T12:33:10-05:00'
draft = false
title = 'Vibe Coding a Native macOS and iOS App From One Shared SwiftUI Codebase'
tags = ['swiftui', 'macos', 'ios', 'vibe-coding', 'opencode', 'deepseek']

[params.cover]
  image = "banner.png"
  alt = "Vibe Coding a Native macOS and iOS App From One Shared SwiftUI Codebase"
  relative = true
+++

Most vibe coding demos I see are web apps. That makes sense, since the feedback loop is a browser refresh and the agent can screenshot the result without asking anyone's permission. Native Apple apps are a different story. There is an Xcode project file nobody wants to hand-edit, a simulator to boot, code signing, and macOS privacy prompts that appear exactly when a script tries to click something. I wanted to know whether the plain-English loop survives all that, so I built a small repo around the question: [vibe-native-app-demo](https://github.com/robertluwang/vibe-native-app-demo).

The app itself is deliberately boring. HelloDemo shows "Hello, World!", a platform icon, a line saying which OS it is running on, and a tap counter button. The whole UI is one 68-line `ContentView.swift`, plus a 13-line app entry point. Both files live in `Sources/Shared/` and compile into two targets, `HelloMac` for macOS 13+ and `HelloiOS` for iOS 16+. The only platform differences are three `#if os(iOS)` / `#if os(macOS)` branches: the SF Symbol (`iphone` versus `laptopcomputer`), the label text, and a minimum window size on the Mac. Boring is the point. The interesting part of this repo is not the app, it is everything around the app that makes an AI agent able to build, run, and verify it without me babysitting Xcode.

## The Xcode project is generated, never edited

The single most important decision in the repo is that `HelloDemo.xcodeproj` does not exist in git. It is generated from `project.yml` by [XcodeGen](https://github.com/yonaskolb/XcodeGen), and the generated project is gitignored. Anyone who has watched an LLM try to patch a `.pbxproj` file knows why. That format is a nest of UUIDs and cross-references, and a model editing it by hand will eventually produce a project Xcode refuses to open. A 53-line YAML file, on the other hand, is exactly the kind of text a model reads and edits well. Adding a Swift file to `Sources/Shared/` needs no project edit at all, since the target picks up the whole folder. Changing a bundle ID or a deployment target is a one-line YAML change followed by regeneration.

My machine runs macOS 13.1 with Xcode 14.2, which pins a few versions whether I like it or not. XcodeGen 2.38.0 is the last release that runs on macOS 13, so that is what sits in `~/.local/bin/xcodegen`, with its setting presets in `~/.local/share/xcodegen`. The Swift version is 5.7, which means no `#Preview` macro and no iOS 17 APIs. Those constraints sound like limitations, and they are, but they are also the kind of thing an agent will happily violate if nobody writes them down. More on that below.

## One Makefile between the agent and the toolchain

Every build and run action in the repo goes through a 51-line `Makefile`:

```bash
make gen        # generate HelloDemo.xcodeproj from project.yml
make run-mac    # build + launch the macOS app
make run-ios    # build + launch in the iPhone 14 Simulator
make open       # open the project in Xcode
make clean      # remove build artifacts and the generated project
```

This looks like ordinary developer convenience, and it is, but for an agent it does something more specific. It removes rediscovery. Without the Makefile, every session starts with the agent figuring out scheme names, derived data paths, simulator names, and bundle IDs, and getting one of them wrong. With it, the agent's whole vocabulary is seven targets. The `run-ios` target alone hides a small chain of `simctl` calls: boot the simulator, open the Simulator app, wait for boot to finish, install the app bundle, launch it by bundle ID. I do not want a model improvising that sequence from memory each time. I want it typed once, tested, and invoked by name.

The Makefile also absorbs the ugliest gotcha on my machine. `xcode-select` points at `/Library/Developer/CommandLineTools` instead of Xcode, so a bare `xcodebuild` fails with "unable to find utility". The fix inside the repo is one exported variable, `DEVELOPER_DIR=/Applications/Xcode.app/Contents/Developer`, set at the top of the Makefile. Every target inherits it, so neither I nor the agent has to remember the workaround, and I never had to change the system-wide setting. When the agent runs `make run-mac` and it just works, that one line is why.

## AGENTS.md is nine lines and earns its place

The agent rules file is short enough to quote in spirit: `project.yml` is the source of truth, run `make gen` after adding files, build through the Makefile targets, keep APIs at Swift 5.7 / iOS 16 / macOS 13 level (`PreviewProvider`, not `#Preview`), put shared code in `Sources/Shared/` and guard platform differences with `#if os(...)`, and do not upgrade XcodeGen through Homebrew because newer releases need a newer Xcode than this machine has.

Nine lines. Every one of them corresponds to a way an agent session can go sideways on this exact setup. A model trained on recent Swift will reach for `#Preview` by default, because most SwiftUI code on the internet now uses it. On Swift 5.7 that is a compile error, and the agent then burns turns fixing a problem it created. Writing the constraint down once, in a file the harness loads at session start, is cheaper than correcting it in every conversation. This is the part of vibe coding that gets skipped in the demos. The prompt is not where reliability comes from. The repo is.

## OpenCode drives, DeepSeek thinks

The agent setup splits into two halves, and the repo's master guide spends a section on this because people keep conflating them. [OpenCode](https://opencode.ai) is the harness: the terminal UI, session history, loading `AGENTS.md`, the file and shell tools, and the loop that feeds command output back to the model. DeepSeek, specifically `opencode/deepseek-v4.1-flash-free` in my config, is the reasoning engine. It reads the prompt, the rules, and the build output, then decides what to edit or run. It never touches the disk directly. OpenCode executes every tool call.

That split is why the workflow is model-agnostic in practice. Switching models is editing one `"model"` field in `~/.config/opencode/opencode.json`, or picking from the TUI. The repo, the Makefile, and `AGENTS.md` do not change. What changes with the model is judgment: how reliably it respects the Swift 5.7 ceiling, how well it calls tools, how much context it holds in a long session. A weaker model needs smaller prompts and closer review. The scaffolding stays the same either way, which is exactly how I want it. I have been burned before by setups where the cleverness lived in one vendor's tooling and evaporated when I switched.

## The loop, and where it still bites

A session looks like this. I start `opencode` in the repo root and describe the change in plain English, something like "Add a platform icon and a tap counter, build both targets, launch them, and show me screenshots." The agent reads the rules and the sources, edits the Swift, runs `make gen` if files changed, then `make run-mac` and `make run-ios`. Verification is not "the build succeeded, trust me". The agent captures the simulator with `xcrun simctl io "iPhone 14" screenshot` and the Mac window with `screencapture`, and I look at both apps side by side. That screenshot pair is committed in the repo as `Docs/hello-demo.jpg`, because proof you can look at beats a green checkmark in a log.

The friction that remains is mostly macOS itself. Scripted clicks and screenshots need Accessibility, Automation, and Screen Recording grants for the terminal app under Privacy & Security. Those grants attach to the terminal binary, so switching terminal apps can make them appear to reset, and the agent's screenshot step starts failing for reasons that have nothing to do with the code. There is no repo-level fix for that. You re-grant the permissions and move on. I documented it in the guide because the first time it happens, you will blame the agent, and it is not the agent's fault.

## Trying it yourself

```bash
git clone https://github.com/robertluwang/vibe-native-app-demo.git
cd vibe-native-app-demo
make run-mac    # build + launch the macOS app
make run-ios    # build + launch in the iPhone 14 Simulator
```

You need Xcode 14.2 or newer, macOS 13 or newer, an iOS 16 simulator runtime, and XcodeGen. Pick a different simulator with `make run-ios SIMULATOR="iPhone 14 Pro"`. To vibe code on top of it, run `opencode` from the repo root with whatever model you have configured, and describe the change you want. The full walkthrough, including the manual no-agent build path and a troubleshooting section, is in `Docs/MASTER-GUIDE.md` in the repo. It runs to 428 lines, which tells you something about how much of this setup is environment knowledge rather than code.

What I take from the experiment is modest. Vibe coding a native app works when the repo does the remembering: generated project instead of a hand-edited one, make targets instead of rediscovered commands, nine lines of rules instead of corrections repeated every session. The model still writes the Swift, and I still review it. But the loop closes, build, launch, screenshot, on both platforms, from one sentence of English. For a Hello World with a tap counter, that is enough. The template is there for whatever I build on it next.

[![Buy Me A Coffee](https://cdn.buymeacoffee.com/buttons/v2/default-yellow.png)](https://buymeacoffee.com/robertluwang)
