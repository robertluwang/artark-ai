+++
date = '2026-12-25T11:11:08-05:00'
draft = true
title = 'huashu-art-motion Reviewed: Art Direction for Explainer Video, Audit First'
tags = ['claude-code', 'video', 'animation', 'design', 'skills']

[params.cover]
  image = "banner.png"
  alt = "huashu-art-motion Reviewed: Art Direction for Explainer Video, Audit First"
  relative = true
+++

My explainer videos have a rendering pipeline I trust and an art direction problem I keep solving by eye. The script, narration, captions, and scenes are text files. HyperFrames and Remotion can move boxes, type, and diagrams around on schedule. What they do not decide for me is whether the result looks like a designed presentation or a slide deck that learned to wiggle.

That gap is why [huashu-art-motion](https://github.com/alchaincyf/huashu-art-motion) caught my attention. It is an art and video animation skill by 花叔, built around layout, typography, fonts, and motion with a point of view. I audited it on December 25, 2026. I have not installed it. The clone triggered an execution-risk check on my side, and copying or running its code stays blocked until I give an explicit go-ahead after that notice. So this post is an audit verdict and an install plan, not a field report from daily use. A companion demo, an artistic presentation piece of roughly ninety seconds, is being made in parallel and still has to pass my review gate. There is no video link yet because there is nothing approved to link to.

## What is actually in the repo

The audited head is commit `c781d1ab5357ff3e9031151f000c1cf9099262e1`, dated December 22, 2026. The skill file calls itself version 1.3.2, and the license is MIT. This is not a thin prompt wrapped around a few examples. The tree holds 521 files and weighs 74 MB without the `.git` directory, 144 MB with it. By type: 206 JavaScript files, 106 Markdown files, 61 PNG images, 45 WOFF fonts, 39 Python files, 22 JPG images, and 9 GIFs. The fonts ship with a `LICENSES.md`, which matters when typography is half the product.

The headline numbers need a careful read. The skill describes 36 implemented styles plus research recipes, stated as 16 in one place and 17 in another, with style cards numbered 01 to 55 and gaps in the numbering. I take that as 36 styles I could actually pick from, and a research shelf behind them, rather than a clean catalogue of 52 finished looks. The explainer side lists nine grammars in the description. Eight are parametric: y1 in a Kurzgesagt direction, y2 Vox collage, y3 whiteboard RSA, y4 storytime, y5 kinetic type, t1 3Blue1Brown, t2 keynote UI, and t3 finance chart. The ninth, y6, is a presenter explainer card.

Underneath sits a copyable engine project: scenes numbered 01 to 55, transitions, motion and camera libraries, parametric clips that take JSON and produce an exact-duration segment through `render.py --spec`, plus demos, a long-scroll piece, a painted-room piece, and a SpaceX reference film. Dependencies are `uv`, `ffmpeg`, and Playwright Chromium. In other words, it renders frames through a browser and assembles them, a family resemblance to tools I already run, with the difference living in the direction layer on top.

## The part I want: a director, not another renderer

Most animation skills I have looked at teach an agent how to move things. This one spends much of its length telling the agent what not to do, and in what order to decide. The storyboard comes first, as a shot table with time, object noun, action verb, camera, on-screen text of eight characters or less, and method. One style, one palette, and one character get locked before the storyboard starts. The opening three seconds must be a concrete small scene, not a title card. One concrete example carries the whole film. Shots run two to six seconds. Text-led shots stay under thirty percent. Adjacent shots change composition, never style.

I recognize my own failures in that list. My explain-video pipeline is good at structure: discussion, deck, script, voice, subtitles, composite. It is weaker at the moment a scene opens and nothing concrete is on screen yet, just a heading and good intentions. A rule that bans the title-card opening and caps on-screen text at eight characters per shot would hurt in exactly the right places.

The camera rules read like punctuation, which is how the skill frames them. Hold still when the viewer is reading or the subject is already moving. Use a slow push, glide, or pull for transitions. Save the punch or slam for accents: a reveal, a reversal, a key number. Go and return, never three pushes in a row. Vary the rhythm by section. The background must have events in it, because a dead background is named as one of the six failure modes, alongside PPT page-turning, copying the demo, having no concrete object, redrawing real material, and the generic AI-slop look.

That last one gets teeth. One palette runs the whole film, picked from eight: paper, poster, ink, navy, bauhaus, snow, wood, and chalk. Each palette has six keys, background, surface, ink, sub, accent, and accent2. Blue-purple gradients and neon are banned outright as AI slop, and the delivery gate measures it: if blue-purple frames reach thirty percent, the check goes red. I have shipped enough violet-tinted tech visuals to know that gate would catch me. My own banner style leans on cool blue and violet edge light, which works for a still cover and would be exactly the wrong habit across a whole film.

Real material gets a rule I also like: show it full-frame, and let code annotate or move the camera only. Redrawing a real screenshot or document as vector shapes is listed as a failure mode. Anyone who has watched an agent lovingly recreate a UI in divs, slightly wrong, knows why.

## Typography and timing rules with numbers attached

The cross-grammar rules are where the skill stops sounding like taste and starts sounding like a spec. One focus per frame. Main to sub type at a ratio of at least three to one. Elements enter over 0.3 to 0.4 seconds and leave in about 0.18. After something lands, hold at least half a second before the next move. The reveal frame lands on a beat or on the narration word. Structure first, then data, then annotation. Color means concept, with three to four semantic colors at most. Transitions happen at a breath or a topic change, not mid-thought.

Two details stood out to me. The first is two frame rates at once: the camera moves smoothly while elements step at 12 frames per second. That stepped element motion is a large part of why hand-made explainers feel drawn rather than rendered, and it is the kind of thing I would never have specified on my own. The second is deterministic seeded random, so a re-render produces the same film. My pipeline already depends on that property for captions and timing. A style system that breaks reproducibility would not survive contact with my workflow.

There are gates behind the rules, not just prose. The repo carries `qa.py`, a film gate, and `deliver.py` checking motion ratio, empty frames, and the blue-purple share, plus a storyboard linter and a clip audit for text bounds. An independent reviewer agent is part of the process. I cannot vouch for how strict these checks feel in practice, since I have not run them. Their existence still tells me the author got tired of the same failures I get tired of, and wrote them down as measurements.

## Where it fits in my stack

My current setup has layers. The explain-video skill is the outer pipeline, from topic to a reviewable narrated video. HyperFrames covers HTML and GSAP motion design. Remotion covers React compositions. A motion-prompt skill holds 264 named motion elements I can ask for by name. And the presentation style I keep coming back to, from 翔宇工作流, is a diagram per concept, huge type, and spring-built entrances.

huashu-art-motion does not replace any of that. Its own engine is a canvas and Playwright frame renderer, close in family to what I already use. What it adds is the layer above rendering: style recipes to choose from instead of inventing a look per video, palettes with fixed keys, a camera grammar, and anti-PPT, anti-slop gates with numbers. The 264 motion elements tell an agent what moves exist. This skill tells it which moves belong in this film, in this style, at this second, and which ones to leave out. That is the part I currently supply by squinting at a draft and saying it feels off.

The honest version of the fit is that I would adopt it as an art-direction reference first and an engine second. If the install goes ahead, the style cards, palettes, and director rules are what I expect to use weekly. The engine has to earn its place against HyperFrames and Remotion, which already render my demos.

## The audit, and the fences in the install plan

The clean parts first. A secret-pattern scan over the tree returned zero hits. A grep for telemetry and analytics across the Python, JavaScript, and Markdown files returned zero hits. The file listing showed no symlinks and no executables. Credentials for the optional services are not in the repo.

The parts that need fences are mostly about things reaching out or drifting. The setup instructions use a floating `uv run --with playwright` and `playwright install chromium`, which pull whatever versions are current on the day. My install plan pins both. A version-check section suggests running `git ls-remote` on tags every thirty days, writes a `.last-update-check` file, and proposes `git pull`. That gets disabled. My rule for community skills is a pinned, audited commit, and an upgrade means reading the diff and re-auditing, not pulling because a timer said so.

Two optional features stay off by default. Voice can come from existing audio or macOS system voices, or from a ByteDance Volcano voice-clone service at `openspeech.bytedance.com`, configured outside the install directory. Optional AI image frames can stand in for people. Both are account-and-credential territory, and neither is needed to judge the art direction. A reference fetcher pulls images from Wikimedia Commons, and the font subsetting step may download LXGW WenKai from GitHub when no local source exists. Those are network calls I want named and deliberate, not discovered in a log later.

The remaining costs are plain. Seventy-four megabytes is heavy for a skill, most of it fonts and images, and it will sit in every backup and sync of the skills folder. The documentation is Chinese-first: the English README is a stub, while the full text runs in Chinese, Japanese, and Indonesian. I read Chinese, so this costs me less than it might cost you, but the reading cost is real either way, and it applies again at every upgrade diff.

So the plan, waiting on my go-ahead, is narrow. Install pinned at `c781d1a`, the commit I audited. Pin the `uv` and Playwright pieces instead of floating them. Disable the version check and its pull suggestion. Leave voice cloning and AI image frames off. Treat Wikimedia fetching and the font download as explicit steps, not defaults. Then judge it on one real presentation, against the demo now in review, before it touches the public skills panel or repo.

## Verdict

As an audit, this passes with fences. The design thinking is the strongest I have seen packaged as a skill: 36 styles and nine explainer grammars would be a catalogue, but the director rules, palettes, camera grammar, and measured anti-slop gates turn it into a way of working. The risks I found are the ordinary kind, floating installs, a self-update nudge, optional cloud voice, and they fence cleanly.

What I cannot tell you yet is how it feels to produce with, because I have not installed it, and this post will not pretend otherwise. That decision sits with me, after the execution-risk check on the clone. If I say go, the next post gets production numbers instead of audit numbers. Until then, the demo at the review gate is the thing to judge, and I will link it here once it earns the link.

[![Buy Me A Coffee](https://cdn.buymeacoffee.com/buttons/v2/default-yellow.png)](https://buymeacoffee.com/robertluwang)
