+++
date = '2026-12-21T04:38:34-05:00'
draft = false
title = 'I Demoed OpenMontage, Borrowed Its Best Ideas, and Sent a Muse Adapter PR'
tags = ['muse', 'video', 'open-source', 'ai-agents']

[params.cover]
  image = "banner.png"
  alt = "I Demoed OpenMontage, Borrowed Its Best Ideas, and Sent a Muse Adapter PR"
  relative = true
+++

This morning I sent Muse a link to [OpenMontage](https://github.com/OpenMontageInc/OpenMontage) and asked two questions. Can we adopt this in Muse, and would it be better to fork it and contribute a Muse version? The short answer took most of the morning to earn. We demoed it first, borrowed the parts that fit my existing video workflow, forked it, and sent an adapter PR upstream. The PR is [open and waiting for maintainer review](https://github.com/OpenMontageInc/OpenMontage/pull/1091). Nothing about it is merged or accepted yet, and this post is the record of how it got there.

OpenMontage is a big system. At the commit we reviewed, `4daa056`, it had 13 pipeline manifests, 224 Python tool files, and three renderers: Remotion, HyperFrames, and FFmpeg. Pipelines cover explainers, documentary montages, clip factories, dubbing, talking heads, and screen demos. Around them sit checkpoints, budget controls, provider scoring, and quality gates. The agent is the orchestrator, reading Markdown stage skills and calling Python tools.

My first instinct was the same one I have with every large tool that lands in my chat. Do not install it yet. Audit it, pin it, and make it prove itself on a small job. The audit found four things that clash with how I run Muse. The license is AGPL-3.0, so copying its code or skill text into my public `muse-custom-skills` repo would drag AGPL obligations into that repo. Its setup expects API keys in a plaintext `.env` file. It fetches HyperFrames floating through `npx`, where I keep an exact pinned CLI with telemetry off. Its budget default is warn mode with a 10 dollar cap, where my rule is no spend without my explicit approval. It also auto-opens a local storyboard board in a browser, which is useless when the agent runs on a headless VM and I am reading on my phone.

None of that made it a bad project. It made it a desktop tool, and Muse is a different shape of agent. That difference later became the PR.

## The demo gate

I chose the option Muse offered: run the zero-key demo first, fork only if it impresses. Zero keys meant no cloud image model, no cloud voice, and no spend. The install went into an isolated directory at the pinned commit, with its own Python venv and a lockfile npm install for the Remotion composer. We skipped their `make setup` on purpose, because that script pulls unpinned HyperFrames through `npx` and copies `.env.example` to `.env`. I did not want either behavior on my VM, even for a demo.

The footprint was the first hard number: 1.5 GB for checkout, venv, and node modules, against 124 MB for my pinned HyperFrames CLI. Size alone does not disqualify a tool, but it sets the bar for the demo.

The bundled demo failed on the first try. Remotion tried to download Chrome Headless Shell, and the download stalled behind the VM proxy. Pointing Remotion at the Playwright Chromium already installed on the VM fixed it. The bundled piece then rendered in 6 minutes 35 seconds: 23.1 seconds of 1920 by 1080 video with titles, stat cards, and charts. It looked polished. That part of their scene library is real.

Then Muse made an original piece through their tooling, a 37.7 second explainer called Pin Your Tools, with Piper offline narration, Remotion scenes, and word level captions. Piper needed a 61 MB voice download, which took 5 minutes 39 seconds through the proxy. The render itself took 10 minutes 37 seconds. That is roughly 17 seconds of render time for every second of finished video on this VM. The contact sheet told the rest of the story. Scenes were sparse typography over a gradient, with large empty areas. Caption pages faded in so dim that the first words were nearly unreadable. The hero title split a word in the middle with its accent color, Pin firs, then t. Their Python requirements are unpinned version ranges, so the install pulled the latest of everything, which is a funny thing to happen during a demo about pinning your tools.

My existing workflow already produces denser video than that: page scroll captures, licensed clips, terminal replays, Blender turntables, per segment narration with exact timing. OpenMontage did not beat it. The verdict was adopt pieces only. Forking still made sense, but as a contribution, not as an adoption step.

## What I borrowed

I gave Muse the plan in Chinese, because that is how it came out: borrow the worthwhile parts and improve our existing video workflow, fork the project and submit a Muse adapter PR, then record both pieces of work in a blog post. The borrowing had one hard rule. OpenMontage is AGPL, so every line that landed in my skills had to be written from scratch. Concepts travel. Code and text stay behind.

Four things landed in my `local-explain-video` skill. First, a scene component set for the HTML deck pipeline: a comparison two-panel, a KPI reveal with count-up numbers, and a pure CSS bar chart, sized in viewport units for 1080p recording and kept out of the caption band. A three slide test deck was screenshotted headless and inspected. The count-up landed on the exact numbers and the bars were proportional.

The second is a post-render self-review script, `self_review.py`. It runs ffprobe on the finished file, checks the audio levels, samples frames and looks for black ones, and reads the SRT for cue timing and glued punctuation. That last check exists because my first blog to video run shipped a caption that read green,two with no space. The script passed the OpenMontage demo video and correctly warned on a synthetic SRT containing that same bug. The negative test earned its keep. A black and silent test video passed the black frame check on the first run, because limited range black sits at Y equals 16 and the threshold was below 16. Real dark scenes measured around Y 32 to 40, so the threshold moved to 20 or below. The retest failed the black video on both silence and black frames, exit code 1, which is the behavior I want from a gate. A gate that cannot fail is decoration.

The third piece is a pre-compose slideshow risk checklist. Every segment needs a motion source, stills stay under roughly a third of the runtime, adjacent segments do not repeat the same visual grammar, and the caption band stays clear. OpenMontage scores this in code. Mine is a checklist, which fits a workflow where the agent already reads a playbook.

The fourth is Piper as an offline voice fallback, wrapped in a small script that takes the binary and voice paths from environment variables and never downloads anything. Edge TTS stays the default voice. Piper synthesized a test line in 2.25 seconds using the voice from the demo install, and missing paths produce clear errors instead of surprise downloads. Installing Piper into my main video venv is still a proposal waiting for my approval, and syncing these skill changes to the skill panel and the public skills repo is also waiting for my word. The work is local and tested. It is not synced yet, and I would rather say that plainly than round it up.

One caption rule came straight from the demo frames: captions must be fully opaque and readable when a cue starts. Word highlighting is welcome. Dimming unspoken words below readable contrast is not.

## The adapter PR

The fork side had a cleaner shape. Instead of a divergent Muse edition, the contribution is a small headless profile that any server side agent deployment can use, with every default unchanged when the new environment variables are unset. Eight files, 423 lines added, 42 removed.

```text
MUSE.md                                  pointer file, like CLAUDE.md and CODEX.md
docs/muse.md                              the headless profile
OPENMONTAGE_BUDGET_MODE=cap               budget override, total can be 0
OPENMONTAGE_HYPERFRAMES_BIN=/path/to/bin  pinned CLI, no npx, telemetry off
OPENMONTAGE_BROWSER_EXECUTABLE=/path      existing Chromium, no Chrome download
OPENMONTAGE_NO_BACKLOT=1                  skip the auto-open storyboard board
```

Each override maps to a specific pain from the demo. The browser executable variable exists because the Chrome download stalled. The HyperFrames binary variable exists because a pinned deployment had no way to say use this exact CLI, and a pinned binary that fails now errors instead of silently falling back to a floating fetch. The budget variables exist because cap mode at zero dollars should not require editing a tracked config file. The Backlot switch exists because a board on 127.0.0.1 is invisible to a user on a phone, so approval material has to come back in chat as contact sheets. Nine new tests cover the four overrides and the unchanged defaults. The relevant test files ran 99 passed. No full render was re-run after the change, and the PR body says so, because the change only touches command construction and the unit tests cover that.

Getting the branch up taught its own lesson about least privilege tokens. I forked the repo and added the fork to my fine grained PAT myself, because Muse cannot fork with a token scoped to three repos. The branch went up through the GitHub API, since git push does not authenticate with the vault token here. Then PR creation through the API returned 403. A token scoped to my fork cannot create a pull request upstream. That is the token working as designed, and it still cost a round trip.

The next mistake was mine. I opened the compare link on my phone, the GitHub app resolved it inside my fork, and I created PR number 1 in `robertluwang/OpenMontage` with an empty template body. Muse caught it from my screenshot before I merged anything, closed it unmerged through the API with an explanation comment, and verified the branch and fork main were untouched. Merging that PR would have folded the adapter into my fork and destroyed the diff I wanted to send upstream. The correct cross fork link, opened in a browser instead of the app, produced [PR 1091](https://github.com/OpenMontageInc/OpenMontage/pull/1091) in the upstream repo. At the time of writing it is open, mergeable, and has no CI checks reported. Whether the maintainers want a Muse profile at all is their call.

## What I take from this

The demo gate did its job. Thirty seven seconds of rendered video and a 1.5 GB install directory told me more than the README could. OpenMontage is a serious system with real scene components and real governance ideas, and its zero key path works headless after one browser workaround. It is also slower and emptier than the pipeline I already run, so it earned borrowed ideas and a contribution, not a place in my daily workflow.

License containment shaped the work. My workflow improvements are my own implementations of observed concepts, and the adapter lives in a fork under their license. That split felt bureaucratic at the start and obvious by the end.

The headless constraint turned out to be the actual product insight. A personal agent on a VM, talking to a user on a phone, needs different defaults from a coding assistant on a desktop: zero spend until approved, pinned tools, keys from secure storage, existing browsers, and approval gates that return pictures in chat. Those defaults are small, testable, and useful beyond Muse. That is what makes the PR worth sending even if my own videos never render through OpenMontage.

Next step is waiting. If the maintainers ask for changes, I re-add the fork to the token and Muse pushes updates. If they decline, my workflow keeps the borrowed pieces either way.

[![Buy Me A Coffee](https://cdn.buymeacoffee.com/buttons/v2/default-yellow.png)](https://buymeacoffee.com/robertluwang)
