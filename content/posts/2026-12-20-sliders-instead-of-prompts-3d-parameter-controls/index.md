+++
date = '2026-12-20T02:00:01-05:00'
draft = false
title = 'Sliders Instead of Prompts: A 3D Parameter-Controls Proof of Concept in Muse'
tags = ['muse', 'threejs', 'blender', '3d', 'tokens']

[params.cover]
  image = "banner.jpg"
  alt = "Sliders Instead of Prompts: A 3D Parameter-Controls Proof of Concept in Muse"
  relative = true
+++

Late last night I sent Muse a post by Chetan Ankola and asked a simple question: can we build a small version of this here, in Three.js, to save tokens. His idea is easy to state. When an AI builds you a 3D scene, it should also build the control panel for that scene. Every meaningful parameter becomes a live slider, grouped by feature, with presets and a before/after toggle. Tuning that normally takes fifty prompt round trips, each one a paragraph of adjectives and a fresh render, happens in seconds by dragging a knob. You see the result while your finger is still on it. The [original post](https://x.com/chetanankola/status/2133864895154393451) has the demo video if you want the polished version of the argument.

I cared about the token side of it. My whole 3D setup in Muse runs on prompt, render, look, prompt again. Blender headless on a VM with no GPU makes every round trip slow, and the words I send back are imprecise. Warmer. A bit less fog. Trees slightly bigger. Muse then guesses what slightly means, renders for two minutes, and I find out whether we agreed. A slider panel turns that conversation into numbers. Numbers I can paste.

## The demo panel

Muse built me a space called 3D Parameter Controls Demo. The scene is a low-poly lighthouse on a small island, and the panel carries 37 live controls grouped under Lighting, Materials, Camera, Weather, Post, and Scene. Sun azimuth, sun elevation, tower color, fog density, tree count, wave height, exposure, vignette. Four built-in presets (Dawn, Noon, Storm, Neon Night), plus save, load, and delete for my own. There is a Snapshot Before button with a hold-or-toggle compare, a reset, and a token-savings counter that shows its assumption on screen, roughly 600 tokens per avoided prompt round trip. The button I actually wanted sits at the bottom: Copy preset JSON.

One honest detour. The first build came back hand-written WebGL, because installing the Three.js package got flagged by an execution-risk check and the builder quietly routed around it. The demo worked, but I had asked for Three.js specifically, since that is the library already pinned in my setup at version 0.180.0. I said rebuild it on Three.js. The second build bundles pinned Three.js r180, shows a small "Three.js r180" badge in the panel so the revision is visible, and the Storm preset, slider counter, compare toggle, and preset save and delete were all driven and verified. That badge matters to me. I do not like trusting a label.

## The handoff test

A panel by itself proves little. The proof is the round trip: I tune by slider, copy the JSON, paste it back to Muse, and Muse reproduces the look from exact numbers with no adjectives from me. So I dialed in a daylight scene on my phone, copied, and pasted this into the chat:

```json
{"sunAzimuth":-55,"sunElevation":38,"sunIntensity":1.35,"sunColor":"#ffe3b3","ambient":0.55,"lampIntensity":0.7,"towerColor":"#e4572e","roofColor":"#274156","terrainColor":"#4e9a51","waterColor":"#177e89","crystalColor":"#7fe7dc","roughness":0.65,"metalness":0.05,"crystalGlow":0.8,"fov":46,"camDistance":30,"camHeight":11,"orbitSpeed":0.35,"autoOrbit":true,"skyColor":"#8ec9e8","fogColor":"#cfe6ef","fogDensity":0.012,"rain":0,"waveHeight":0.35,"waveSpeed":1,"wind":0.5,"cloudCover":0.45,"exposure":1.05,"saturation":1.08,"contrast":1.02,"vignette":0.35,"islandScale":1,"treeCount":34,"treeSize":1,"crystalCount":10,"spinSpeed":1,"waterLevel":0}
```

Muse saved it as `preset.json`, built the same island in a standalone Three.js page driven by that file, and screenshotted it headless at 1280x720. The whole render took about six seconds. A deterministic seed means the same JSON always produces the same frame, trees and crystals in the same spots, which is exactly the property you want from a handoff format.

![The preset rendered back in Three.js r180, headless screenshot, about 6 seconds](render-threejs.jpg)
*Three.js r180, 1280x720, about 6 seconds. My slider settings, reproduced from the JSON alone.*

The accounting was honest too. 34 of the 37 parameters apply to a still image. Orbit speed, auto-orbit, spin speed, wave speed, and wind are motion settings, so they do nothing in a frozen frame. Camera azimuth is not in the preset at all, so Muse picked 38 degrees for composition and said so. Two critique rounds fixed tower bands hidden inside the body and a lamp beam too strong for daylight, logged in a QA file, well under the loop cap in my Blender checklist.

## The same JSON in Blender

Then I asked for the same preset in Blender Cycles, because that is where my serious renders live. Same geometry numbers, same camera, same deterministic placement, 1280x720 at 64 samples. It took 2 minutes 2 seconds on CPU. Four critique rounds: the tower cropped at the top because Blender read the 46 degree field of view horizontally until the sensor fit was set vertical; the lamp beam came out opaque tan because a MixShader factor was inverted; the AgX view transform desaturated my preset colors to slate, so we switched to the Standard transform for color fidelity. Fog density and the saturation, contrast, and vignette settings were not reproduced in that version. No volumetrics, no compositor. The gaps were stated, which I appreciate more than a clean-looking lie.

![The same preset in Blender Cycles, simple low-poly scene, 2 minutes 2 seconds](render-blender-simple.jpg)
*Blender Cycles, 64 samples, 2m02s. Softer shadows and real light bounce, same numbers.*

## My verdict, and the actual lesson

Here is where I pushed back. The idea is good. The model is simple. Next to a realistic demo target, cones for trees and cylinders for a tower do not impress, and I said so.

That pushback produced the clearest insight of the night. Sliders control the look. They do not control asset quality. No setting on that panel turns a cone tree into a pine, because the panel only exposes what the scene already contains. Chetan's demo impresses because detailed geometry, textures, and post-processing already exist underneath the controls. The controls are the interface. The asset is the ceiling.

So Muse upgraded the Blender scene, same preset, procedural only, no downloaded assets or textures. The detailed version has 671 objects and about 54k polygons. Displaced terrain with a grass, rock, and sand slope blend. 46 shoreline rocks and a stepping-stone path. A lighthouse with a stone plinth, a framed door, spiral windows, a gallery railing with 28 posts, and a glass lamp room. Layered foliage trees, a foam ring at the shore, a Nishita sky driven by my sun angles (Blender 5.3 renamed that sky model to MULTIPLE_SCATTERING, which broke the first run), volumetric fog from my fogDensity value, and my saturation, contrast, and vignette applied in post. Five preview critique rounds plus the final render hit the loop cap of six in my checklist. The final frame, 1280x720 at 96 samples with AgX, took 13 minutes 36 seconds.

![The same preset with detailed procedural geometry in Blender Cycles, 13 minutes 36 seconds](render-blender-detailed.jpg)
*Blender Cycles, detailed procedural scene, 96 samples, 13m36s. A detailed diorama, still short of photoreal.*

Self-score against a photo demo went from 4 out of 10 to 6 out of 10. The remaining gaps are visible if you look: trees still read clay-like, the water washes pale on the sun side, the sky is pale away from the sun, the foam ring edge shows as a disc, and AgX shifts my tower color toward salmon. Closing that last stretch needs sculpted geometry or texture libraries. Knob turning will not do it, which is rather the point.

## What I am keeping

One JSON file drove three renders at three quality tiers: Three.js in about 6 seconds, simple Cycles in 2 minutes, detailed Cycles in 13 and a half minutes. The preset is the contract between my taste and the machine. I tune visually at zero token cost, Muse receives exact numbers instead of adjectives, and the same numbers reproduce the same frame in whichever engine the job needs.

The cost did not disappear. It moved. It moved into render time, and into modeling detail that somebody, human or agent, still has to build once before the sliders have anything worth controlling. That is a trade I will take. Prompt round trips burn tokens and patience on every iteration. A good panel and a good asset are built once and reused.

Next time a scene needs tuning, I want the panel first and the adjectives never.

[![Buy Me A Coffee](https://cdn.buymeacoffee.com/buttons/v2/default-yellow.png)](https://buymeacoffee.com/robertluwang)
