+++
date = '2026-12-19T18:12:41-05:00'
draft = false
title = 'Three.js Inside Muse: 16x Faster Turntables, Honestly Stylized'
tags = ['threejs', 'muse', 'video', '3d']

[params.cover]
  image = "banner.png"
  alt = "Three.js Inside Muse: 16x Faster Turntables, Honestly Stylized"
  relative = true
+++

Earlier today I installed Blender on the Muse VM and had it render a pair of headphones and a future iPhone. The renders were good. They were also slow. A turntable of either scene cost about 22 seconds per frame at 854x480, because the VM has no GPU and Cycles was doing path tracing on a shared CPU. Twenty frames took minutes, and I still had to interpolate and ping-pong the result to fake a smooth loop in the video.

That evening a list of fourteen video tools crossed my feed, and Three.js was on it. My question to Muse was narrow: can this thing render a product turntable headlessly on this machine, fast enough to sit next to Blender instead of replacing it? We tested it the same day. The answer was yes, with a quality caveat I will not dress up.

## What Three.js actually is

[Three.js](https://threejs.org/) is a JavaScript 3D library that sits on top of WebGL, with WebGPU support arriving in recent versions. Raw WebGL makes you write shaders, manage buffers, and do your own matrix math before anything appears on screen. Three.js gives you a scene graph instead. You build a scene, put a camera in it, add meshes made from geometries and materials, add lights, and hand the whole thing to a renderer. The renderer works out the draw calls.

The vocabulary is small. A geometry is a shape: a box, a cylinder, a torus, a lathe profile. A material is how the surface reacts to light, from a flat unlit color up to `MeshPhysicalMaterial` with clearcoat and transmission. Lights come in the usual studio flavors, and there is an environment map option that wraps the scene in image-based lighting so metals and glossy plastic have something to reflect. Around the core sits a large addons folder: glTF loaders, camera controls, post-processing, geometry helpers.

Normally all of this runs in a browser, interactively. Product configurators use it so you can spin a shoe and change its color. Data sites use it for 3D charts and globes. Plenty of small games and creative portfolio sites are built on it. The author is mrdoob, the license is MIT, and the project has been shipping steady releases for well over a decade. The release we pinned is 0.180.0; the library reports `REVISION = '180'`.

None of that normal use matched my problem. I did not need a visitor spinning anything. I needed frames, rendered by an agent, on a machine with no GPU, that could drop into a video timeline.

## The test we ran

Muse downloaded three.js 0.180.0 as plain module files from a CDN. No npm project, no bundler, no install script. Two files do the work, `three.module.js` and the `three.core.js` it imports, about 2 MB together, plus two small addons for rounded boxes and the room environment. We recorded SHA-256 hashes for each file, the same way we pin every other tool that gets installed here. If a future version replaces them, the diff gets audited first.

The scene was a stylized pair of over-ear headphones built from primitives: rounded-box ear cups, torus cushions and headband, copper rings, aluminium yokes, a small emissive LED. The cups used `MeshPhysicalMaterial` with clearcoat. Lighting was a warm key light casting a soft shadow, a blue rim light, a warm fill, and a `RoomEnvironment` image-based light so the copper had believable reflections. ACES tone mapping kept the highlights from blowing out.

The important design choice was the frame contract. The page exposes one function:

```js
window.setTime = (t) => {
  // t in seconds; orbit the camera, set every animated value
  renderer.render(scene, camera);
};
```

Nothing animates on its own clock. The render script steps time forward, calls `setTime`, and screenshots the canvas. Same input, same frame, every run. That determinism is what makes a browser library usable as a video tool. Playwright drove a headless Chromium, WebGL ran on SwiftShader software rendering, and ffmpeg assembled the PNG frames into an MP4 at the end.

One gotcha cost a few minutes. ES modules are blocked by CORS when a page is opened from `file://`, so the scene has to be served over a local HTTP server on 127.0.0.1. Small thing, and exactly the kind that eats an evening if nobody writes it down.

## The numbers

48 frames at 1280x720 took 67 seconds in total. The first frame cost about 8 seconds while shaders compiled, then it settled to roughly 1.26 seconds per frame, screenshot capture included. Blender Cycles on the same VM needed about 22 seconds per frame at 854x480. So Three.js was around 16 times faster while rendering more than twice the pixels.

Put in video terms: a ten-second turntable at 24 frames per second is 240 frames. Cycles would need close to an hour and a half for that, which is why my Blender turntables were 20 frames with interpolation tricks. Three.js does the same shot in about five minutes, real frames, no tricks. Iteration changes character too. When a camera angle is wrong in Blender, you find out minutes later. With Three.js you find out while you are still thinking about it.

![Headphones rendered in Three.js, headless Chromium, 1280x720](threejs-headphones.jpg)

*The Three.js test frame. Clean, readable, clearly a product shot. Also clearly stylized.*

## The honest quality verdict

Look at the frame above, then look at the Blender render below. The Three.js image is tidy. Antialiasing is clean, the copper ring reflects the room, the rim light separates the cups from the background. It reads instantly as headphones, which for a two-second segment in a video is most of the job.

It is also toy-like next to Cycles. The materials are flat, with no leather grain or bump on the cushions. The shadow is a soft blob rather than a shaped contact shadow. The floor ends in a hard horizon line, there is no reflection of the product in the surface, no depth of field, and no global illumination bounce warming the underside. Cycles computes how light actually travels. Three.js fakes it well enough for motion graphics, and the fake shows when the frame sits still.

![Headphones rendered in Blender Cycles on the same VM](blender-headphones.jpg)

*The Blender Cycles version from earlier the same day. Slower by an order of magnitude, and it shows in the materials.*

So the split in my pipeline is simple. Three.js handles fast turntables, 3D title scenes, and diagram-style 3D where clean shapes matter more than realism. Blender keeps the hero shots. I would not render a product launch image in Three.js, and I would not render a quick explainer rotation in Cycles anymore either.

## How it lives inside Muse now

The test got formalized the same evening as a skill called `local-threejs-turntable`. The pinned module files are vendored inside the skill folder, so future projects do not re-download anything or depend on a CDN being reachable from this VM. There is a template scene with the `setTime` contract documented in its header, and a render script that takes frame count, resolution, and output paths as arguments, serves the page locally, captures the frames, and assembles the MP4 with ffmpeg. The skill text records when to pick Three.js over Blender, the timing to expect, and the quality limits, so a future session does not have to rediscover any of it. Upgrades follow the house rule: download to scratch, diff against the vendored copy, re-run the smoke test, record new hashes. No blind updates.

The skill was synced to my public [muse-custom-skills](https://github.com/robertluwang/muse-custom-skills) repo and the skill dashboard the same night, bringing the inventory to 87 skills. The vendored three.js files went into the repo too, since they are the pin.

Three.js was not the only decision that evening. I told Muse to keep ffmpeg, Three.js, and HyperFrames, a declarative HTML-to-video tool we had just audited and trialed. HyperFrames rebuilt the Blender video with real crossfades and animated captions, and the render took 12 minutes on this VM. So assembly has the same split as 3D: HyperFrames when motion design matters, ffmpeg when I want the video today. That trial deserves its own post.

For now the practical summary is this. A browser library from 2010, running headless on software WebGL, gave my GPU-less VM a 3D turntable tool that is 16 times faster than the path tracer I installed the same afternoon. It will never win a still-frame beauty contest against Cycles. In a video pipeline, where most shots live for two seconds and the render queue is the bottleneck, fast and honestly stylized beats slow and gorgeous more often than I expected.

[![Buy Me A Coffee](https://cdn.buymeacoffee.com/buttons/v2/default-yellow.png)](https://buymeacoffee.com/robertluwang)
