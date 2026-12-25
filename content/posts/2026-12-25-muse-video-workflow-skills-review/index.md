+++
date = '2026-12-25T09:15:01-05:00'
draft = false
title = 'Video as Code on Muse: My Workflow and Skills, Reviewed'
tags = ['muse', 'video', 'remotion', 'hyperframes', 'blender']

[params.cover]
  image = "banner.jpg"
  alt = "Video as Code on Muse: My Workflow and Skills, Reviewed"
  relative = true
+++

A video project on my Muse machine is mostly text files. The script is text. The scenes are HTML, React, or Python. Narration timing comes from generated audio, and ffmpeg joins the pieces at the end. If a caption has a typo, I fix one line and render again.

That is the appeal of video as code for me. It diffs in git, it re-renders the same way twice, and one source can drive the picture, the voice, and the subtitles. Two videos on my channel came out of this setup on December 19, 2026: [I Audited Six Muse Skills and Installed Three](https://youtu.be/mNltEhZTYIY), at 2:33, and [I Rejected Two 1 MB 3D Engines and Installed Blender Instead](https://youtu.be/wUyMpAx7RUU), at 2:14. This post reviews the workflow and skills behind them, slow parts included.

One credit first. I watched a video by 翔宇工作流, [an eight-step AI editing workflow built around Remotion](https://youtu.be/cRsNCh_HvsA), and the presentation quality stuck with me: spring entrances, count-up numbers, animated diagrams instead of static slides. I do not need his multi-agent workflow right now, and I am not copying his text or assets. The presentation style pushed me to install Remotion properly and test it against what I already had.

## The inventory: 104 skills, 32 of them video-relevant

As of December 25, 2026, this machine has 104 skills installed: 59 system and 45 custom. The inventory reports 102 green and 2 yellow, the yellow pair being pre-existing large system skills, shopping and hotel-booking. The public subset is 102 skills, 59 system plus 43 custom, synced the same day to [my muse-custom-skills repository](https://github.com/robertluwang/muse-custom-skills) at remote commit `fc88883`, secret scan clean.

Two custom skills stay out of that sync on purpose. `local-concat`, my notes on the Concat desktop editor, is demo-gated until a demo impresses me. `local-github-upstream-pr` was never approved for public sync. So 104 installed minus 2 held back equals 102 synced.

The convention that keeps this manageable is pinning. A community skill installs at one audited commit, with an `UPSTREAM.md` in its folder recording where it came from. No blind pulls: an upgrade means reading the diff and re-auditing. Syncing to the panel and public repo happens only when I say so, after a demo.

Of the 45 custom skills, 32 exist for video work:

| Group | Skills | Count |
|---|---|---|
| Outer pipeline | local-explain-video, local-muse-video-prompt, local-motion-prompt, local-concat (gated) | 4 |
| Renderers | local-hyperframes, local-hyperframes-cli, local-hyperframes-registry, 14 local-remotion-* sub-skills | 17 |
| 3D and visuals | 10 blender-* skills, local-threejs-turntable | 11 |
| Total | | 32 |

`local-explain-video` is the workflow skill that runs everything below, installed in October and amended heavily on December 19 and 21. `local-motion-prompt` is a vocabulary layer: 264 named motion, camera, and diagram elements in 11 packs, picked by number and rebuilt in whichever renderer fits. The Blender set is a 10-of-28 subset pinned at commit `164b01d`, driving Blender 5.3.1 headlessly. The Three.js skill vendors three.js 0.180.0, pinned with hashes recorded.

## Architecture: one pipeline, three renderers

The layering is the part I would keep in a rebuild. Explain-video is the outer workflow. HyperFrames, Remotion, Blender, and Three.js are segment renderers. ffmpeg is the cutter and encoder underneath. Every path ends the same way: code produces frames in a headless browser or Blender, ffmpeg encodes H.264 with AAC audio. What differs is where the timeline and the cut live.

Explain-video has two modes. In deck mode, an HTML slide deck is the source of truth, Playwright records the animations in real time, and caption images are overlaid at composition. That made the first published video. Its weakness is caption timing estimated from character counts, so a cue can land a beat off.

Dynamic-edit mode, the default for blog-to-video since December 19, splits a piece into about ten segments with one visual source each: a Blender turntable, a Playwright scroll capture, a licensed clip, an animated terminal replay. Each segment gets its own text-to-speech render, so timing is exact by construction. Captions are ASS with an explicit 1920x1080 play resolution, loudness normalizes to -16 LUFS, and ffmpeg assembles the segments. Two house rules keep it from looking like a slideshow: at most about a third of segments may be static, and no two adjacent segments share a visual grammar.

HyperFrames compositions are HTML and CSS with one paused GSAP timeline, seeked frame by frame in Chrome, so renders are deterministic. Its registry blocks, roughly 450, are untrusted code until read. Pinned here at commit `cf5707f`, CLI `hyperframes@0.10.52`, 124 MB installed. My rule since December 19: keep ffmpeg, Three.js, and HyperFrames side by side, HyperFrames when motion design matters, ffmpeg for speed and fallback.

Remotion arrived on December 25, 2026: 14 sub-skills from remotion-dev/skills at commit `2d81424`, skill version 4.0.551, about 968 KB across 271 files. A Remotion video is React components where each frame is a function of `useCurrentFrame()`, with a Studio preview and CLI rendering. It suits precise animation, charts, and data-driven or batch video, the presentation style from the reference video. It is an additional option here and replaces nothing unless I ask.

Blender 5.3.1 (388 MB tarball, 1.3 GB extracted) renders hero shots with Cycles on CPU; Three.js does fast stylized turntables.

| Need | Tool | Why |
|---|---|---|
| Motion design, animated titles | HyperFrames | GSAP timeline, deterministic seeking |
| Charts, count-ups, batch animation | Remotion | React, frame as a function |
| Fast assembly, captions, loudness | ffmpeg | Under everything, no ceremony |
| Realistic 3D hero shot | Blender Cycles | Real light and materials, slow |
| Quick stylized 3D | Three.js | About a second per frame |
| A named camera move | local-motion-prompt | Pick by number, port anywhere |

## Walkthrough: blog post to YouTube

The second video shows the whole path: 2:14, 10 chapters, 130.2 seconds of narration in 10 segments. Visuals were two Blender turntables, six scroll captures of GitHub and blog pages, two CC BY 3.0 Big Buck Bunny clips, and an animated QA terminal. I judged it much better than the first, and both shipped the same day.

1. Write the script as segments, one visual idea each.
2. Render voice per segment with Edge TTS, `en-US-AndrewNeural` in both videos. Per-segment audio makes timing exact. This machine needed `SSL_CERT_FILE` pointed at the system CA bundle, because the egress proxy breaks the bundled certificates, plus a one-line HTTP library patch in the presentations environment.
3. Generate assets: Playwright scroll captures, Blender or Three.js turntables, outside clips only with a license I can name. No background music by default.
4. Build captions. Deck mode overlays caption PNGs because libass renders huge captions here. Dynamic-edit writes ASS plus a standalone SRT. Caption text gets eyeballed: run one shipped a spacing bug reading "green,two", caught in frame inspection.
5. Compose with ffmpeg, burn captions, land loudness at -16 LUFS.
6. Pass the self-review gate: a script probes the file, checks audio levels, samples black frames, verifies SRT timing and punctuation, extracts frames. I still eyeball frames; the gate cannot judge taste.
7. Review in chat. The MP4 comes to me first and nothing uploads until I say upload. Thumbnail text is audited word by word, the channel handle verified, and the live page checked after publishing.

Video one went from my 08:32 request to a delivered MP4 at 09:09, approval pause included; my only complaint was generation time. Seeing the file before the public does is the actual feature.

## Measured numbers

All measured on this virtual machine, which has no GPU. Render time is the honest cost of determinism.

| Job | Result |
|---|---|
| Blender Cycles turntable, 854x480 | About 22 seconds per frame |
| Blender Cycles headphones, 1280x960, 64 samples | 3 minutes 11 seconds |
| Three.js turntable, 48 frames at 1280x720 | 67.3 seconds, about 1.3 seconds per frame |
| HyperFrames rebuild of the 133.77-second video two | 12 minutes 4 seconds, about 5.4 seconds per output second |
| Remotion demo, 6.0 seconds, 1920x1080, 30 fps, 180 frames | About 90 seconds render and encode, about 15 seconds per output second |

Three.js is roughly 16 times faster per frame than Cycles, and looks like a clean toy beside it. Both stay.

Setup counts as workflow cost. The Remotion demo install pulled 238 packages, 259 MB of node_modules, in 59 seconds, remotion and CLI pinned at 4.0.551, React 19.3.1. Rendering took about 90 seconds, but wall clock was 2 minutes 13 seconds because the CLI spent about 37 seconds retrying a usage event after encoding. The demo file is 330,408 bytes; both published videos are 1920x1080 with burned captions, English SRT, and a custom thumbnail.

## Safety fences

HyperFrames ships PostHog telemetry on, a skill beacon, and a media-use skill funneling toward HeyGen sign-in and credits. My rules: every run sets `HYPERFRAMES_NO_TELEMETRY=1` and `DO_NOT_TRACK=1`, only the pinned CLI runs, and auth, cloud, share, publish, media-use, and update commands are forbidden. Media-use was excluded at install. GSAP and fonts are localized, so renders make no CDN requests.

Remotion is free for individuals and organizations up to three people, which covers me, and its terms apply although the skills repo has no LICENSE file. The fence: never buy a license, open Stripe, sign in, or invite anyone without my explicit approval; the license sub-skill is reference-only. No `@latest`; versions pin exactly and new dependencies need a question first. One disclosure: in the demo, the CLI attempted a usage event four times after encoding despite the free-license flags, each timing out at 10 seconds. Nothing was confirmed sent, but the free path does not suppress the attempt.

General rules cover the rest: audit, pin, demo before sync, secret-scan before anything public. Rejected tools, including two small 3D engines, had their remains deleted. OpenMontage, an AGPL project reviewed December 21, was not adopted wholesale; its useful ideas were rewritten as my own code inside explain-video, and a pull request from my fork awaits its maintainers.

## Honest limits

No GPU is the big one. Cycles is CPU-only, Eevee fails headless without Vulkan, and realistic renders take minutes to tens of minutes. A 96-sample detail demo took 13 minutes 36 seconds and scored itself 6 out of 10.

Browser downloads stall through the egress proxy. Remotion's Chrome Headless Shell download stops with a "no data for 20 seconds" error, as it did in the OpenMontage demo. The workaround is `--browser-executable` pointing at the Playwright Chromium already installed; HyperFrames uses the same browser. Renders need temp space under home; system temp is 512 MB tmpfs.

HyperFrames owes two fixes from its trial rebuild: three-line caption cues can overlap an animated chip, and loudness landed at -13.2 LUFS against my -16 target. Until then it needs hand-checking on narrated pieces.

YouTube is a limit too. Advanced features are not unlocked, so description links are not clickable. I chose about two months of channel history over face-video or government-ID verification, with a check on February 19, 2027. Nobody starts ID verification for me.

Concat, explored December 24, is a different wall: a native editor with a built-in local MCP server that Muse on the web cannot reach on my MacBook's localhost, and the project locks while open. The honest workflow is sequential handoff: brief, local rough cut, my hand adjustments, Mac export. It is not installed and the demo choice is still mine. CapCut with Codex is an official remote MCP with uploaded footage, unavailable on US networks when checked.

The voice is a network dependency. Edge TTS sends narration text to Microsoft. An offline Piper fallback script exists and downloads nothing, but Piper is not installed yet.

## How to copy this

Order matters more than tools:

1. Start with one outer workflow skill owning script, voice, captions, assembly, and a review gate. Mine is local-explain-video, in the [muse-custom-skills repository](https://github.com/robertluwang/muse-custom-skills).
2. Add one motion renderer: HyperFrames if you think in HTML and CSS, Remotion if you think in React. Pin the version, disable telemetry before the first render.
3. Keep ffmpeg assembling and encoding, with a written loudness target. Mine is -16 LUFS.
4. Add 3D per segment: Three.js for fast stylized motion, Blender when realism is the point. Measure seconds per frame before promising a deadline.
5. Audit community skills, pin commits, record upstreams, demo before syncing. Rejecting a tool after audit is normal.
6. Gate uploads on a human watch: captions, thumbnail text, then publish and verify the live page.

Next on my side: a Remotion presentation-style video, the Piper install, the two HyperFrames fixes, and the Concat demo decision. The bottleneck is now my judgement about what is worth making, which is where I wanted it.

Versions for reproducibility: HyperFrames CLI 0.10.52 at `cf5707f`, Remotion 4.0.551, skills at `2d81424`, Blender 5.3.1, skills at `164b01d`, three.js 0.180.0, Edge TTS `en-US-AndrewNeural`, ffmpeg assembly. Inspiration: [翔宇工作流](https://youtu.be/cRsNCh_HvsA). My videos: [the skills audit](https://youtu.be/mNltEhZTYIY) and [the Blender decision](https://youtu.be/wUyMpAx7RUU).

[![Buy Me A Coffee](https://cdn.buymeacoffee.com/buttons/v2/default-yellow.png)](https://buymeacoffee.com/robertluwang)
