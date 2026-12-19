+++
date = '2026-12-19T10:12:40-05:00'
draft = false
title = 'From Blog Post to YouTube in One Morning: Reviewing My Muse Video Pipeline'
tags = ['muse', 'video', 'youtube', 'pipeline']

[params.cover]
  image = "banner.png"
  alt = "From Blog Post to YouTube in One Morning: Reviewing My Muse Video Pipeline"
  relative = true
+++

At 8:32 this morning I sent Muse a link to my own post on X and said create a video for YouTube for this blog. The post was the audit I had published about an hour earlier, [I Audited Six Muse Skills and Installed Three](https://robertluwang.github.io/artark-ai/posts/2026-12-19-audited-six-muse-skills-installed-three/). By 9:09 I had a finished MP4 in the chat to review. I watched it, said it looked good except the generation took a bit long, and only then asked for the upload. The video is now public on my channel: https://youtu.be/mNltEhZTYIY

That sequence matters to me. The pipeline did not ask for a YouTube channel first, and nothing went public before I had seen the file. This post is a review of how the run actually went, including the parts that wasted time, and what I want changed before the next video.

## How the pipeline is put together

The video skill I use is called explain-video. It came from a community skill pack I installed in October, and today was its first full run on this machine. The design choice I like most is that an HTML slide deck is the source of truth. There is no timeline editor and no project file in a format only one tool can read. The deck is code, so it diffs, it re-renders the same way twice, and one file carries both the visuals and the narration text.

Each slide holds its spoken lines in a `data-narration` attribute. From that markup the pipeline writes a framework file, then `narration.json`, `narration.txt`, and a human readable `narration.md`. The text file keeps one blank line separated paragraph per slide, and that structure is load bearing, because the subtitle builder uses paragraph boundaries to place the pauses between slides.

Assembly is one script:

```bash
S=~/workspace/custom-skills/local-explain-video/scripts
bash $S/build_video.sh presentations/audited-six-muse-skills \
  --tts edge --voice en-US-AndrewNeural --bgm none
```

Under that, text to speech produces the voice track first, and the measured audio duration becomes the master clock. Slide timing, captions, and the recording all scale to the voice, never the other way around. Playwright then opens the deck in a headless Chromium, plays the slide animations on that timeline, and records it. ffmpeg trims the browser startup surplus off the head of the recording, burns the captions, normalizes the voice loudness, and muxes the final MP4.

Today's output was 10 slides and a 394 word English script. The finished file runs 2:33, which is 152.93 seconds, at 1920x1080 and 30 frames per second. It is 14.9 MB, with burned in captions, a separate 47 cue SRT file, a 1280x720 thumbnail, and a metadata file holding the title, description, chapters, and tags. No background music, on purpose. A synthesized pad sounds bad, a real track invites a copyright claim, and the narration carries a video this short fine on its own.

## The first failure was a permission prompt

The first build stopped before it really started. Muse needed two external connections and I declined both, because I did not recognize what I was being asked to approve. One was playwright.dev, to download the Chromium browser that records the deck. The other was Microsoft's speech service, which is where the Edge TTS voice comes from.

I asked what playwright.dev is for, and whether the download was a one time thing. It is, and once that was explained in plain terms I approved both and the build went through. But the order was wrong. The explanation should have come before the prompt, not after I had already said no once. A permission dialog with an unfamiliar domain is exactly the kind of thing I train myself to decline, and the pipeline walked straight into that.

This is the same lesson as the skill audit from this morning, pointed at my own tooling. If a run needs to download a browser and call a speech service, say so up front, in one short list, before anything tries to connect.

## The environment was not ready

Neither Playwright nor edge-tts was installed on this machine. The build created a Python virtual environment at `~/workspace/presentations/.venv` and installed Playwright, Pillow, and edge-tts into it. That part was mechanical. The voice step was not.

This machine reaches the internet through an egress proxy that intercepts TLS with a local certificate authority. edge-tts pins its own certificate bundle, so it rejected the connection. The fix was to point it at the system bundle with `SSL_CERT_FILE`. Then a second problem showed up underneath the first: the proxy strips the `Connection: upgrade` header on the websocket handshake response, and the HTTP library in the venv refused the upgrade. That took a one line patch inside the venv.

Both fixes are small and both are now documented where I keep machine specific lessons, so the next run should not rediscover them. Still, a pipeline that needs two undocumented environment fixes on its first run is not finished. The skill was written and tested on a Mac. This machine is Linux behind a proxy, and the gap between those two environments is where the morning went.

## Captions caught two real bugs

The part of the pipeline I now trust most is the verification step, because it earned it. Before delivering the file, Muse extracted frames at several timestamps and actually looked at them. That caught a spacing bug in the burned captions, where a cue read "green,two" with no space after the comma. The captions were re-rendered and re-burned.

The re-render exposed something worse. The compose script has two caption paths. One uses ffmpeg's libass subtitle filter, and on this machine that path renders captions huge, covering the slide content. The other path renders each caption as a transparent PNG with Pillow and overlays it, and that one is correct. The delivered video uses the PNG path. But a script that silently picks the broken path depending on which ffmpeg filters happen to exist is a trap for the next run, possibly by a future me who does not remember this morning.

There is also a softer caption problem that shipped. Cue timing is estimated by distributing the known script text across the measured audio duration, weighted by character count. It lands close, but a cue can appear a beat before or after the exact spoken word. For a review copy that is fine. For something I publish every week, I would rather render the voice one slide at a time, so every slide boundary and caption cue has a real timestamp instead of an estimate.

## The generation time complaint is fair

My exact feedback after watching was that it looked good except for the longer generation time. The clock says request at 8:32, video in chat at 9:09. That 37 minutes includes my own approval pause, the first time downloads, the two environment fixes, and a caption re-render. The upload and publish step later took from 9:46 to 10:04, including sign in codes and a phone verification.

I cannot tell you how those minutes split across deck writing, voice, recording, and composing, because the pipeline does not measure its own stages. That is a real gap. Right now "generation felt long" is a vibe, not a number I can act on. My expectation is that the next run is much faster, since Chromium and the venv are cached and the fixes are documented. But that is an expectation, not a measurement, and I would rather instrument the stages and know.

## YouTube had its own gates

There is no direct YouTube connector in Muse, so the upload went through YouTube Studio in the browser. Sign in needed me to confirm which Google account owns the channel, then a texted code. The upload itself was clean. Processing finished, the copyright check found no issues, and the title, description, chapters, tags, category, and English subtitles all went in as prepared.

Two gates were waiting behind that. Adding a custom thumbnail required a one time phone verification. I approved it, entered the code, and the thumbnail from the blog banner went on. Clickable external links in the description are a separate tier, advanced features, and that one offers a six second video of my face, a government ID upload, or building channel history for about two months. I chose to wait. The links in the description are plain text until YouTube unlocks them, and I have a check scheduled for February 19, 2027 to see whether they have turned clickable.

None of that is the pipeline's fault, but a channel readiness check belongs in the workflow before the first upload, not discovered in the middle of one. Thumbnail verification, advanced features, subtitle upload, metadata. Know the gates before you are standing at them with a finished video.

## What worked and should stay

The numbers in the video matched the blog exactly, down to the 72 skills and the 1.1 second post read, because the deck was authored from the local `index.md` source instead of from memory or a summary. The thumbnail reused the blog banner, which had already been audited word by word that morning, so there was no new image text to get wrong. Chapters in the description came from the real slide timeline, not from guessing where topics start. And the review gate held: MP4 in chat first, my approval, then upload. That order is the whole reason the permission prompt incident was a delay instead of a problem.

## Improvements, in the order I want them

First, a preflight manifest. Before a build starts, list every external connection it will make, what each one is for, and whether it is one time or per run. Chromium download once, speech service per render. No surprises inside permission dialogs.

Second, pin the toolchain. The venv and Chromium now exist on this machine, and the proxy fixes are written down. That knowledge should live in the skill itself, with a setup check that verifies the environment before authoring starts, so a missing browser fails in the first minute instead of the twentieth.

Third, fix the caption path. Force the PNG overlay captions in the compose script, or detect the libass rendering problem and refuse it loudly. Add a small test for caption text spacing so "green,two" never reaches a frame check again.

Fourth, per slide voice rendering for exact caption and slide timing, replacing character weighted estimates.

Fifth, stage timing. Log how long framework, deck, voice, recording, captioning, and composing each take, and print the split at the end of a run. Then the next time generation feels long, we will know which stage to fix.

Sixth, a channel readiness checklist and a standard output bundle. Every run should end with the same set: MP4, SRT, thumbnail, and metadata file, plus a note on which YouTube gates are already cleared for the channel. A vertical Shorts cutdown from the same deck would be a nice addition later, but it is below the items that fix correctness.

## Verdict

The pipeline produced a publishable video from a blog post in one morning, on its first run, on a machine it was not written for. The design decisions are sound: HTML deck as source of truth, audio as master clock, verification frames before delivery, review before upload. The weaknesses are all in the seams around that core. Permissions explained too late, environment assumed instead of checked, a caption path that can silently choose wrong, and no timing data to argue with.

Those are fixable, and most of them are one time costs. I will judge this pipeline by the second video, not the first. If the next run goes from link to review copy without a permission surprise or an environment detour, then it is a tool. Until then it is a promising morning.

[![Buy Me A Coffee](https://cdn.buymeacoffee.com/buttons/v2/default-yellow.png)](https://buymeacoffee.com/robertluwang)
