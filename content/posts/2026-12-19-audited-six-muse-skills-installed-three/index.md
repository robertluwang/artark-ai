+++
date = '2026-12-19T07:32:25-05:00'
draft = false
title = 'I Audited Six Muse Skills and Installed Three'
tags = ['muse', 'skills', 'security', 'twitter']

[params.cover]
  image = "banner.jpg"
  alt = "I Audited Six Muse Skills and Installed Three"
  relative = true
+++

This morning someone sent me a list of six Muse skills that are making the rounds on Chinese X. Free X reading with no login, a skill manager, a self-learning skill, a video prompt workflow, a catalog of thousands of skills. The usual pitch is clone and go. I do not clone and go. A skill is instructions plus, sometimes, code that runs on my machine with my files around it. So I read all six first, checked what each one actually does, and installed three of them. This post is the audit trail, plus what I found when I inventoried every skill already on the machine.

The six candidates were muse-xkit, Agent Reach, muse-skill-manager, muse-active-learning, muse-video-prompt-skill, and awesome-muse-skills. One of them, Agent Reach, has been on my machine since October, so that part of the review was mostly checking whether it still earns its place. The other five were new to me.

## What I installed

muse-xkit was the easy yes. I asked Meta for an X connector back in September and there still is not one, because X is not a Meta property. Agent Reach can read X, but only with account cookies, and I was not willing to hand a cookie to a third party tool. xkit reads public X content with no API key and no cookies. The main script is one Python file, about 4,900 lines, standard library only (there is also a small MCP server form and a test suite in the repo), and every capability sits on a chain of public channels: FxEmbed for reading posts and comments, public Nitter instances for search, a few search indexes behind that, trends sites for the trending board. When one channel dies, the next one takes over, and the output tells you which channel actually answered.

Reading the code before running it mattered here, because the script is about 4,900 lines and talks to a lot of hosts. What I found was better than I expected. Redirects are validated so a channel cannot bounce requests at my local network. Responses are capped. Post text comes back wrapped as untrusted content, which is the right posture for text written by strangers. The optional paid channels, Grok search, Keenable, an AI/ML API leg, a Weir helper, are all off unless you configure them. I still wrapped the entry point in a small shell script that forces those legs off, disables the Exa leg because my free Exa quota was already rate limited that morning, and stops it from auto-starting a local SearXNG or probing for Tor. The wrapper is the configuration. There is no settings file to drift.

Then I ran it. The status command probed every channel: FxEmbed post reading and comments were up, one Nitter instance out of twenty five candidates was search usable, the trends boards answered, and the direct search legs were rate limited, which is what happens when you have no Tor circuit to rotate. A search for "muse-xkit" returned four real posts in about fifteen seconds through the merged Nitter and Startpage legs. Reading a post took 1.1 seconds. The trends board came back with post counts. That is the whole verification story. It works today, through channels nobody guarantees tomorrow, and the tool is honest about that in its own output.

The second install was muse-skill-manager, mostly because the first install made me ask how many skills I actually have. This one is a read only inventory script, about 290 lines of standard library Python. I read it end to end before running it. It scans the system skill directory and my custom skill directory, parses each SKILL.md, and reports name, category, size, whether it ships scripts, and whether the description mentions API keys or payment. It also lists git projects, cron files, and global rule files by name and count only. It does not read their contents. Usage frequency comes back as unknown because there is no call log to read, and the script says so instead of inventing a number from file timestamps. That restraint is why I trusted it.

The third was muse-video-prompt-skill, a workflow for Muse's built in video generation: a six part prompt template, splitting long pieces into roughly ten second segments chained by snapshot, stitching with ffmpeg, and extracting frames after every generation to check what the model actually did. The only code is a 38 line frame extractor that calls local ffprobe and ffmpeg, no network, no credentials. The catch was in the text. The skill carried the author's personal defaults, Taiwan accent Mandarin dialogue on every video and replies in Simplified Chinese, and it referenced two companion skills I do not have. I stripped those parts and kept the workflow. A borrowed skill should not quietly change how my assistant talks to me.

## What I did not install, and why

muse-active-learning has no code at all, three markdown files that teach the agent to check memory when stuck, search GitHub for a method, get my approval, and save what worked. The direct risk is low. The problem is that it wants a forced routing rule in my global AGENTS.md with a very wide trigger, and it keeps its own method file next to my existing memory. Checking memory first, searching when stuck, asking before applying a new method, and turning repeated methods into skills is already how my setup behaves. Installing it would add a second, competing memory and a global rule that fires on almost any hard task. I skipped it. Low risk is not the same as useful.

awesome-muse-skills is a catalog, currently claiming 3,461 skills, 901 written for the repo and 2,560 imported from elsewhere. The repo holds over 9,800 files. The README says every import was safety scanned, and that may be true, but it is the author's claim and I cannot verify three thousand instruction files. Installing the catalog wholesale would also flood the trigger space. Every skill description competes for the agent's attention on every task. A catalog is a thing you search when you know what you are missing, then audit the one candidate you pick. That is how I used this list of six, and it worked fine.

Agent Reach stayed as it was. It has been installed since October 4 in an isolated venv, no sudo, no login channels configured. The health check that morning showed Bilibili search reachable, the Twitter, Reddit, and Xiaohongshu channels still off by design, and Exa rate limited on the free quota. xkit now covers the X reading gap that Agent Reach left open, without cookies. The two tools overlap less than the pitch suggests.

## The full inventory

The skill manager's first run counted 72 skills: 59 built in with Muse under /opt/muse/skills, and 13 custom ones under ~/workspace/custom-skills. That directory split is the whole answer to "which ones did I install." Built in skills are read only and update with Muse. Custom ones are mine to audit, pin, and delete.

Health came back 70 green and 2 yellow. Both yellows are built in skills, shopping at about 77 KB of instructions and hotel booking at about 21 KB, flagged only for context size. Nothing of mine was flagged. The one overlap candidate group was video: my explain video pipeline, the handwriting stand up skill, and the new video prompt skill. They sound adjacent and do different jobs, narrated slide decks, animated handwriting stories, and generated video prompts. The tool lists them for a human to judge instead of declaring a conflict, which is the correct behavior.

Category counts were rough because the classifier is keyword based. Twenty six skills landed in "other," which says more about the classifier than the skills. The named buckets were life services 10, information search 9, office 7, programming 5, video 4, AI creation 4, images 3, social 2, automation 1, and skill management 1, which is the new manager counting itself. I would not publish those numbers as analysis. As a map of where the weight sits, they are fine.

The thirteen custom skills break down by provenance. Four came from limin112's min-skill in October: explain video, freetoken bots, handwriting stand up, and the WeChat publishing template. Three were built locally in September from PDFs I supplied: human writing and the two blog banner skills. The blog pipeline skill was written locally after the first end to end publish run, which is the same pipeline producing this post. Agent Reach came from Panniantong's repo. The three from today each carry an UPSTREAM.md in their folder recording the repo, the exact commit I audited, what I changed locally, and how to roll back. One folder is just recovered notes from earlier learning. Nothing on the list surprised me, and that is the point of the exercise. If an inventory ever does surprise you, you have a problem that started earlier.

## The dashboard

After the inventory I had Muse build a management panel from the same data, following the skill manager's own panel spec. It is a space in the sidebar, seeded from the real inventory JSON, no sample data. Top stats show the 72 total, the 59 and 13 split, health distribution, and the overlap group count. Search covers names and both Chinese and English introductions. Filters cover category, source, and health, and the source filter is the one I asked for explicitly: built in versus installed later. Every card shows the health dot, category and source tags, introduction, file size, whether it ships scripts or mentions keys, usage marked unknown, and a copyable invocation example. Custom cards carry a provenance line with repo, pinned commit, and install date, and the three new skills link to their repos. Stars and personal notes persist, and they survive an inventory refresh. When I install something new, Muse reruns the inventory and updates the panel through a replace action that reports what was added, removed, or changed health. There is no daily auto refresh. The panel changes when the machine changes, which is when I say so.

The custom skills and the dashboard inventory are now in a public repo, [robertluwang/muse-custom-skills](https://github.com/robertluwang/muse-custom-skills): all thirteen skill folders as installed, the inventory JSON and report that seed the panel, and the refresh script. I scanned it for passwords, PINs, tokens, and cookie values before publishing and found only mentions, no values. Third party skills keep their upstream licenses, and the pinned ones carry their UPSTREAM.md audit notes. If you run Muse, the provenance table in the README is the fastest way to see what I actually use.

## The rules I ended up with

Three installs, two rejections, one keep. The pattern that made the decisions easy was boring. Read the code before running it, all of it when it is small, the risky parts when it is not. Pin the exact commit you audited and write down what you changed, because upstream will move and your memory of the audit will not. Wrap tools that have optional paid or credential bearing channels so the off state is enforced by the entry point, not by a promise. Strip personal defaults out of borrowed instruction files. Treat catalogs as search indexes, not installers. And keep an inventory you can regenerate, because "what is running on my machine" should be a query, not a memory test.

None of this is fast. Auditing six repos and building a dashboard took a morning. The alternative is an assistant whose behavior is shaped by thousands of lines of instructions I never read, which is the one configuration I am not willing to run.

[![Buy Me A Coffee](https://cdn.buymeacoffee.com/buttons/v2/default-yellow.png)](https://buymeacoffee.com/robertluwang)
