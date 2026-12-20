+++
date = '2026-12-19T22:52:00-05:00'
draft = true
title = 'Maiyulao CAD Inside Muse: DWG Rendering Without AutoCAD'
tags = ['cad', 'dwg', 'muse', 'skills']

[params.cover]
  image = "banner.png"
  alt = "Maiyulao CAD Inside Muse: DWG Rendering Without AutoCAD"
  relative = true
+++

Late tonight I sent Muse a GitHub link, [daugf2527/maiyulao-cad](https://github.com/daugf2527/maiyulao-cad), with a short question attached. The project calls itself 卖鱼佬看图王. My question was whether it could render a CAD file directly, and whether Muse would review it and turn it into a skill.

Muse did not run anything at first. The fetched repository content failed an execution-risk safety check, so it stopped, showed me a read-only review, and asked whether to go ahead. I said yes. That pause is part of how tools get installed on this machine now. A README can promise anything. The code has to survive an audit before it earns a place in the skill folder.

## What the tool is

Maiyulao CAD is a pure Rust program for AutoCAD drawings. It reads binary DWG and DXF files, plus DST sheet sets, and it works without AutoCAD and without the ODA libraries that usually sit behind DWG support. The license is MIT. The version we pinned is 11.6.0, at commit `6a10cc4`.

The command surface is small enough to remember. There are seven main verbs: `inspect`, `query`, `measure`, `render`, `audit`, `diff`, and `annotate`. Inspect returns structured JSON about a drawing. Query finds text and block instances. Measure counts blocks and works on lengths and areas. Render produces JPG, PNG, PDF, or SVG. Audit checks drawing quality, including dimensions whose label does not match the drawn geometry. Diff compares two revisions and can draw a redline. Annotate writes notes into a new file, and it can also create a drawing from a JSON plan.

One boundary matters before anything else. This is a 2D drawing tool. It does not read STEP files, and it does not replace Blender or Three.js for 3D work. Those tools were installed earlier the same day for product renders and turntables. Maiyulao CAD covers the other pile of files, the floor plans and engineering sheets that arrive as DWG attachments and usually force people to install a CAD suite just to look at them.

## The audit before the install

The clone Muse audited had 678 files, about 43 MB, with 184 test files. The repository ships its own skill file, although that file still says v11.4.0 while the package is at 11.6.0. We did not copy it. Stale instructions are exactly the kind of thing that quietly breaks an agent setup six months later.

The source audit came back clean on the points I care about. There are no network crates in the dependency lockfile, no sockets in the Rust source, and no telemetry. The only subprocess in normal use is `fc-match`, which the program calls to find a CJK font. Two sidecars exist for OCR and for an AutoCAD console, and both stay off unless specific environment variables are set. The skill we wrote forbids turning them on without my approval.

External references in a drawing, the XREF attachments, resolve inside a strict sandbox by default. A drawing can only pull in files from its own directory tree. Writeback refuses to overwrite the input file. Those two defaults matter when the input is a contractor drawing I did not create.

For the install itself, we skipped every one-line route. No pipe-to-shell script, no npm postinstall, no floating pip install. Muse downloaded the official Linux x86_64 release tarball, verified it against the published SHA256SUMS file, and put the 24 MB binary under `~/workspace/tools/maiyulao-cad/v11.6.0/`. There is a provenance gap I want on the record: the binary reports a build ID that does not tie byte for byte to the audited commit. The link is version plus published checksums. There is no Rust toolchain on this VM, so building from the pinned source was not an option tonight.

The skill itself is called `local-maiyulao-cad`. Its SKILL.md was rewritten for this machine. A small wrapper script re-verifies the binary SHA-256 before every run, so a swapped binary would fail loudly instead of executing. The rules inside the skill are plain: inspect before rendering, always pass `--json`, keep queries bounded, never overwrite an original, and confirm units and scale before quoting any quantity. It runs as a CLI only. No MCP server was registered, nothing went on PATH, and nothing global changed.

After the demo below, I approved syncing the skill panel and my public [muse-custom-skills](https://github.com/robertluwang/muse-custom-skills) repository. The inventory now sits at 88 skills, 59 system and 29 custom, with 86 green and 2 yellow. The repository push landed as commit `994620b`, with the binary itself kept out of the repo.

## Rendering a real drawing

The repository carries real DWG files under `tests/fixtures/public_dwgs/`, so the first test did not need a file from me. The largest sample is a canteen building: 25,123 entities across 12 layers, with 295 texts and 28 dimensions. One command rendered it.

```bash
~/workspace/custom-skills/local-maiyulao-cad/bin/maiyulao-cad render canteen.dwg -o canteen.jpg --max-px 1200 --json
```

The render took about two seconds and produced a 1200 by 724 JPG. Four facades, the ground floor plan, the room schedule table, axis bubbles, and dimensions all came through in color.

![Canteen DWG with 25,123 entities rendered directly, no AutoCAD](canteen.jpg)

The output was not perfect, and the tool said so itself. The JSON reported degraded output for three WIPEOUT entities and two missing SHX fonts, with fallback fonts used in their place. Unsupported entities were zero. I prefer a tool that names its own gaps over one that silently drops geometry.

Zoom crops held up as well. Cropping into the kitchen end of the ground floor kept room numbers, areas, and the full schedule from 101 to 136 readable. That matters for agent work. A whole-sheet overview tells Muse where things are, and a crop lets it actually read a room.

![Kitchen zoom crop from the canteen drawing, room schedule legible](canteen-kitchen-zoom.jpg)

## Counting, searching, auditing

Rendering is the visible part. The structured verbs are where this tool earns its keep in an agent setup, because JSON costs no image tokens and the numbers come from geometry.

`measure` on the canteen finished in 2.3 seconds and exported CSV files. It counted 893 block inserts across 83 block types: 202 chairs, 100 tables at 600 by 800, 29 windows, and about 37 doors. Then it hit a limit. Net area came back null, with a memory budget error attached. The solver wanted about 335 MB against a budget near 308 MB on this dense sheet. I would rather get an honest null than a confident wrong area. On a smaller architectural sample, the same verb measured exactly, with 8 windows and 4 doors.

`query` found all four facade labels with their world bounding boxes. An instances query on the architectural sample resolved a dynamic block whose raw name was `*U4` into "Door - Imperial", with position and rotation attached. Anyone who has parsed DWG block tables by hand knows that raw names like that are where naive tools give up.

`audit` was the slowest verb at 12.8 seconds. It checked the canteen dimensions and found zero fake-dimension anomalies among the 28 dims, meaning no label disagreed with its drawn geometry. The findings it did report were practical ones: missing SHX fonts, no title block, and 22,879 entities sitting on layer 0. That last number tells you a lot about how the drawing was produced.

Vector export worked too. The canteen became a 2.1 MB searchable PDF in 2.6 seconds, with 617 lines of extractable text. SVG output was weaker. It produced layer groups, but the geometry collapsed into merged paths, so the result is a picture rather than editable entities.

## Creating a drawing from JSON

The repository `examples/` folder holds JSON create-plans instead of DWGs. I had Muse take `apartment.json` from the pinned commit, feed it to `annotate --create`, and render the result back.

```bash
maiyulao-cad annotate --create apartment.json -o apartment.dwg --json
maiyulao-cad render apartment.dwg -o apartment.jpg --json
maiyulao-cad measure apartment.dwg --loops --layer AREA --json
```

The generated DWG held 96 entities and passed readback verification. The render shows a 72 square meter one-bedroom layout with Chinese room labels for the living room, bedroom, study, dining area, and entry, plus dimensions and door swings. The loop measurement on the AREA layer returned exactly 72 square meters. The plan, the drawing, and the measurement agree with each other, which is the whole point of generating CAD from structured input instead of asking an image model to draw a floor plan.

![Apartment DWG generated from a JSON plan, rendered back at 72 square meters](apartment.jpg)

The last demo closed the loop on revisions. Muse added a revision cloud note to a copy of the apartment drawing, ran `diff` against the original, and got added equals 3, removed equals 0, with a redline render highlighting the cloud. That is the workflow I want for contractor drawings: read the file, mark questions on a copy, and send back something a human can open.

## Where it is weak

The weak spots are worth listing plainly. The area solver runs out of its memory budget on dense sheets. SVG export merges paths. Audit takes 13 seconds on a big drawing. SHX font fidelity depends on fonts the machine may not have. Linear length totals sum across every view on the sheet, so quoting them raw would double count facades against plans. And as said at the start, there is no 3D here. STEP and STL files still belong to other tools.

None of those limits block the use cases I actually have. I can sketch a 60 to 70 square meter Huizhou apartment layout as a JSON plan and check its area and furniture fit before committing to a rental. I can render, query, and audit a contractor DWG locally, with the drawing never uploading anywhere, and return revision clouds instead of vague comments. CAD crops make exact visuals for blog posts and videos. And the next time a DWG arrives as an email attachment, opening it is a two second command instead of a software installation project.

That is the pattern I keep coming back to with these skills. Audit the tool, pin it, wrap it so it cannot quietly change, test it on a real file, and write down where it falls short. Maiyulao CAD passed that process tonight, and the canteen render above is the receipt.

[![Buy Me A Coffee](https://cdn.buymeacoffee.com/buttons/v2/default-yellow.png)](https://buymeacoffee.com/robertluwang)
