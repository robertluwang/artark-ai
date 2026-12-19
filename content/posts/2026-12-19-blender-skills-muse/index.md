+++
date = '2026-12-19T16:33:32-05:00'
draft = false
title = 'I Rejected Two 1 MB 3D Engines and Installed Blender Instead'
tags = ['blender', 'muse', 'skills', '3d']

[params.cover]
  image = "banner.png"
  alt = "I Rejected Two 1 MB 3D Engines and Installed Blender Instead"
  relative = true
+++

This afternoon I sent Muse a link from X and asked a short question: can you install it?

The link was Bob, a 3D engine for AI agents that fits in about 1 MB and claims to be faster than Blender. By the end of the afternoon Bob was uninstalled, a second engine called Sculta had been audited and rejected, a third tool called Brush had been explained and set aside, and Blender 5.3.1 was installed on the Muse VM with ten new skills driving it. Muse then rendered a pair of headphones and a future iPhone I had asked it to imagine. I said I was impressed, and the skills got synced to my dashboard and my public skills repo.

This post is the honest version of that afternoon, including the parts that wasted time.

## Bob: fast, tiny, and useless for a head

Bob is written in a language called Rattle and ships as a single prebuilt binary. The repo was one day old when I found it. Muse stopped before installing and laid out the risk plainly: a checksum in the same repo proves the binary matches the repo, not that the binary was built from the source. I approved a sandboxed install only. The binary ran under bubblewrap with no network, no home directory, no environment, and one writable project folder. The upstream installer never ran and no MCP server was added.

The smoke test was genuinely good. A steel plate with five holes evaluated in about 8 milliseconds, watertight, genus 5, GLB exported, render verified. Then I asked for a young man's head.

What came back was a stylized bust built from ellipsoids: swept hair, dot eyes, a crew-neck shirt, a walnut plinth. It was clean and it was crude, and no amount of tweaking was going to turn primitives and booleans into a person. I said the quality was useless for that purpose, and Muse agreed without arguing. Bob's benchmarks are scripted mechanical parts, where Blender's startup time dominates. "Killed Blender" is marketing.

I chose uninstall over a mechanical-part test. The skill folder, the wrapper, and the binary were deleted, then the output files too, at my request. Nothing of Bob remains on the machine.

## Sculta and Brush: two different noes

Sculta is the original Bob was imitating. Its language is the one Bob copied, and it has things Bob lacks: STEP export, dimensioned SVG blueprints, gears, threads. Muse cloned it for a read-only audit and found a small Rust dependency tree and an installer that verifies its own checksum. That is a better supply chain than Bob's. But the modeling ceiling is the same primitives, the renderer is weaker, and I had just watched that ceiling up close. When Muse offered a sandboxed mechanical test, I said stop and delete the audit clone. Nothing of Sculta was built, run, or installed.

Brush was a different conversation. It is Gaussian splatting: photograph a real place or object from many angles, run COLMAP to recover camera positions, train millions of soft 3D blobs until renders match the photos. The output can look near-photorealistic, but it is a splat file, not a mesh. You cannot print it, measure it, or edit it, and it needs a GPU this VM does not have. Good tool, wrong machine, wrong job. It stayed uninstalled too.

## Blender: the boring answer wins

Then I asked the obvious question. How about Blender, and how big is it if Muse installs it?

The answer was 388 MB to download and about 1.3 GB extracted, against 148 GB free on the VM. Size was never the real constraint. The real constraints are no GPU, about 8 GB of RAM, and shared CPU, which means Cycles rendering on CPU and no Eevee at all, because Eevee needs Vulkan and this VM has none.

I sent Muse a repo I had found: EL4CTEO/blender-skills, 28 Blender skills and 45 headless tools for coding agents. Muse audited it before touching anything. No network imports anywhere in the skill scripts. Subprocess appears only in the headless runner launching Blender itself. That is the kind of boring result I want from an audit.

We installed a subset of ten: core, hardsurface modeling, geometry nodes, sculpting, PBR materials, lighting, rendering, export pipelines, asset QA, and gaussian splats. Each folder keeps its upstream LICENSE and an UPSTREAM.md recording the pinned commit, 164b01d, version 2.1.1. No MCP bridge, no live session, no npm installer. The folder names keep the upstream blender- prefix because the runner discovers sibling tools by globbing blender-*/scripts, which is a small detail that would have broken quietly if we had renamed them to match my other skills.

Blender itself came from a blender.org mirror, because blender.org returns 403 to this VM's curl. The tarball's SHA-256 verified against the release checksum file, then the tarball was deleted. It lives under ~/workspace/tools/ and uninstalling is deleting one folder plus the ten skill folders.

## Prove it before syncing

I did not let Muse sync the dashboard right away. I asked for a demo to impress me first.

The first demo was a studio product shot of over-ear headphones, built from one Python script: oval ear cups, leather cushions with procedural noise bump, copper rings, aluminium yokes, a cable swooping to the floor, four area lights, depth of field. The final render took 3 minutes 11 seconds at 1280x960 with 64 Cycles samples. Preview iterations were about 18 seconds each, which is the number that actually matters for working this way.

![Headphones studio render built and rendered by Muse in Blender](headphones.jpg)

The part I liked most was not the render. The asset QA skill checked my own scene and found real defects: unapplied scale on the cups and cushions, open curve ends on the headband. Muse fixed both, re-ran the check, and got a pass. Then the export skill produced a verified web GLB, 22 meshes and 54,396 triangles, with no warnings. A tool that catches its own mistakes is worth more to me than a tool that is merely fast.

Then I asked Muse to imagine and build a future iPhone. It named it iPhone Aura: a 6.8 mm titanium slab, glowing edge strip, full-width camera bar with three flush lenses, color-shifting ceramic back, glowing MagSafe ring. The screen texture was drawn procedurally too, aurora wallpaper, Montreal weather at minus 6, activity rings, glass icons. That render took 3 minutes 53 seconds.

![Future iPhone concept imagined, built and rendered by Muse in Blender](future-iphone.jpg)

Neither render is perfect. The headphone sliders are blocky. The iPhone icons are pastel glyphs, not real app icons. But compare either one with Bob's ellipsoid head from a few hours earlier. Materials, lighting, bevels, and QA are a different league, and this is the floor of what Blender can do, not the ceiling.

## Sync, then write it down

I said I was impressed, and Muse synced both places. The skill dashboard went from 72 skills to 82, exactly the ten Blender skills added, stars and notes preserved. The public muse-custom-skills repo got the ten folders, the refreshed inventory, and README updates, pushed through the GitHub API as commit 187dfca and verified live. Blender itself stays out of the repo. Nobody needs my 1.3 GB binary in git.

What I take from the afternoon is simple. The 1 MB engines are real engineering and they are fast at the narrow thing they do. But an agent with a scriptable, mature tool and skills that include verification beats an agent with a tiny binary and a benchmark. Bob evaluated a plate in 8 milliseconds and could not make a head. Blender takes 18 seconds for a preview and catches its own geometry mistakes. I know which one I want on the machine.

The skills are in my public repo if you want to audit them the same way: https://github.com/robertluwang/muse-custom-skills

[![Buy Me A Coffee](https://cdn.buymeacoffee.com/buttons/v2/default-yellow.png)](https://buymeacoffee.com/robertluwang)
