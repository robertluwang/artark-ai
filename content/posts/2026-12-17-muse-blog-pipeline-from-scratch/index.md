+++
date = '2026-12-17T13:34:47-05:00'
draft = false
title = 'Rebuilding My Muse Blog Pipeline From Scratch'
tags = ['muse', 'hugo', 'github', 'blogging', 'automation']

[params.cover]
  image = "banner.png"
  alt = "Rebuilding My Muse Blog Pipeline From Scratch"
  relative = true
+++

Earlier today I gave Muse one sentence and a GitHub link: write a tech blog based on my [vibe-native-app-demo](https://github.com/robertluwang/vibe-native-app-demo) repo. Muse read the repo, drafted a 1,527-word post for this site, generated and audited a banner, ran the site validator with the draft flag flipped off so the post was actually checked, and pushed it as a draft commit, `16c5361`. Nothing went live until I said "Publish it now." Then came a second commit, `21d235f`, and a check of the live page, its social card image, the homepage listing, and the paragraph count. The whole thing felt routine, which is exactly why I want to write down how it works. Routine means the setup is doing the remembering. If I switched to a different Muse account tomorrow, or if you wanted the same arrangement on yours, none of that memory would come along. This post is the rebuild manual, and the machinery itself now lives in a template repo, [muse-blog-pipeline-template](https://github.com/robertluwang/muse-blog-pipeline-template), so a fresh Muse can clone it and follow along.

## What already exists before Muse touches anything

The blogs themselves are plain Hugo sites. `artark-ai` is the tech blog you are reading, `life` is my personal one. Both live in public GitHub repos under my account, both use the PaperMod theme, and both deploy to GitHub Pages through a GitHub Actions workflow that runs on every push to `main`. The workflow validates the posts, builds with `hugo --minify`, and deploys the result. That part needs no Muse at all, and it matters for the rebuild story: the repos carry their own conventions in executable form.

Each repo has three scripts in `scripts/`. `new-post.sh` scaffolds a post bundle, a folder under `content/posts/` holding `index.md` and its banner image, with TOML front matter and `draft = false`. `check-posts.sh` validates front matter before the build, catching things Hugo itself happily renders wrong, like a cover image declared in front matter but missing on disk. `fit-banner.py` normalises a banner to 1200 by 630 pixels, the shape social cards render at, and archives the full-resolution original under `banners/originals/`. Because these scripts live in the repos, a fresh Muse only has to clone them to inherit the rules. My published posts do the same job for tone and structure. They are the examples a new setup reads when a written rule and actual practice disagree, and practice wins.

So the assumption for everything below is narrow: the Hugo repos exist, with scripts and CI in place, and the Muse account is blank. No skills, no memory of me, no GitHub credential, no local clones. That is the state I would face on a new account, and it is the state you would face copying this setup with your own two repos substituted for mine.

## Step one: clone the repos somewhere persistent

Muse works on its own Linux machine with a home directory that persists between conversations. I keep working clones under `~/pdata/github/`, one folder per repo:

```bash
mkdir -p ~/pdata/github
cd ~/pdata/github
git clone https://github.com/robertluwang/artark-ai.git
git clone https://github.com/robertluwang/life.git
```

Both repos are public, so cloning needs no credential. That sentence hides a trap I fell into early on: a successful clone, fetch, or pull proves nothing about write access, because anonymous reads of a public repo succeed with no token at all. My pipeline skill says this in plain words now, because I once treated a clean pull as evidence that authentication worked. It was not evidence of anything.

Before writing any post, Muse pulls first. I also edit these repos from my own devices, and backup commits land several times a day, occasionally changing site conventions. A draft written against yesterday's clone can quietly break today's rules. The pull is cheap. Skipping it has cost me a correction commit.

## Step two: teach Muse four skills

A skill in Muse is a saved playbook, a `SKILL.md` file under `~/workspace/custom-skills/` that Muse loads when a task matches it. My blog setup uses four, and the division of labour between them is the part people usually get wrong when they copy it.

One writing skill serves both blogs. Mine is called human-writing, and it holds the voice rules: English only, first person, 1,000 to 2,000 words, real commands and real numbers, and a red-line checklist applied before saving. The checklist bans em dashes, promotional vocabulary, formulaic structures, and the summary-sounding endings that make text read machine-made. A tech post and a personal post differ in subject, and I want them to sound like the same person wrote both, so the writing rules stay shared.

The banner skills split. `artark-ai` gets a tech visual skill: near-black charcoal background, cool blue and violet edge light, emerald accents for deployment states, the exact post title large and readable. `life` gets a personal visual skill: a minimalist sketchbook style, Morandi earthy palette, crayon and gouache textures, wobbly lines. Two skills, chosen by blog, never swapped. A sketchbook banner on a post about GitHub tokens would look like a filing error, and a cinematic dark banner on a post about a road trip would look like a movie poster for a grocery run.

The fourth skill, muse-blog-pipeline, is the conductor. I had Muse distill it from the first end-to-end run on October 4, after the mistakes were still fresh. It holds the order of operations and the guardrails: pull first, scaffold with the repo script, keep the front matter shape exactly as scaffolded, write with the human-writing skill, audit the banner, validate, push the draft, publish only on my explicit word, then verify the live page. On a fresh account you would create the first three skills from descriptions like the ones above, run one post by hand with Muse, and then ask Muse to save the workflow as the fourth skill, corrected by whatever went wrong in that first run. That order matters. A pipeline skill written from imagination encodes guesses. One written from a real run encodes scars.

## Step three: give Muse a narrow GitHub credential

Muse needs to push commits, and this is where I was most deliberate. The credential is a fine-grained personal access token from GitHub, scoped to exactly two repositories, `life` and `artark-ai`, with contents read and write permission and nothing else. Not my whole account. Not every repo I own. If the token ever leaks, the blast radius is two public blogs.

The token goes into Muse's Secure Vault through a custom connector setup, entered by me on a secure page. I never paste it into chat, and Muse never sees the raw value. Helpers on the VM handle a surrogate placeholder, and the real token is swapped in only on approved requests to `api.github.com`. After setup, a small check script verifies the scope against the live API: both blog repos report push permission, and a control private repo that was not selected returns 404, which is the correct answer. That negative test is the one that proves least privilege. A token that can see everything also passes the positive tests.

One deliberate absence: the `gh` CLI on the VM is logged out, and stays logged out. I tried the broad OAuth login first, then removed it the same day once I understood how much access it carried. The narrow token plus two small helper scripts replaced it.

## Step four: push through the API, because git push cannot work

Here is the least obvious part of the whole setup, and the one that ate my first push. The vault surrogate is exchanged for the real token only on Bearer-header API requests. Git over HTTPS sends credentials as Basic auth, which is never exchanged, so `git push` with the surrogate fails with GitHub's "Invalid username or token" even though the token is perfectly valid. No credential helper fixes that. I know because I built one and watched it fail.

The working write path is a Python helper, `gh_api_push.py`, that commits through the GitHub Git Data API. It reads the current `main` head, uploads each file as a blob, builds a tree on top of the current tree, creates a commit, and fast-forwards the branch. It does not delete files and it does not force-push. A typical draft push looks like this:

```bash
PYTHONPATH=/opt/muse/skills/custom-connector-setup/bin \
python3 ~/workspace/custom-connectors/custom.legacy-github/bin/gh_api_push.py \
  --owner robertluwang --repo artark-ai \
  --message "Draft: Rebuilding My Muse Blog Pipeline From Scratch" \
  --local-root ~/pdata/github/artark-ai \
  --file content/posts/2026-12-17-muse-blog-pipeline-from-scratch/index.md \
  --file content/posts/2026-12-17-muse-blog-pipeline-from-scratch/banner.png
```

The `PYTHONPATH` prefix is a wart in my current copy of the script, which points at a stale module path. On a fresh setup I would fix the import instead of documenting the workaround, and I am leaving the wart visible here because pretending the command is cleaner than it is would break the first person who copies it. After the API push, Muse syncs the local clone with `git fetch origin` and `git reset --hard origin/main`, so local and remote agree before the next post starts.

## Step five: one post, end to end

With the setup in place, a post runs the same way every time. Muse pulls the target repo, then scaffolds with the repo script, `bash scripts/new-post.sh "Title" --slug short-slug --tags a,b,c`, run through `bash` because the script is not executable in the clone. The scaffold writes the front matter, including `relative = true` in the cover params. That one line decides whether the social card image resolves against the page bundle or the site root. Without it the page looks fine and every shared link renders with no banner, which is the worst kind of bug: invisible to the author, obvious to everyone else.

Muse writes the body under the human-writing rules and verifies factual claims with live checks before they go in. A claim counts as verified only when the exact operation it describes succeeds. Then the banner: generated by the visual skill for that blog, then read back and audited string by string. Image models invent small print. I have rejected banners carrying a made-up card product name, a fake cardholder, and a settings file that never existed. The audit is a human step wearing a checklist, and it has caught something often enough that I would not automate it away. The approved banner goes through `fit-banner.py`, never a plain copy, so it lands at 1200 by 630 and the original is archived.

Validation runs twice, and the second run is the one that counts. `check-posts.sh` lists drafts and skips them, so a passing run on a draft proves almost nothing. Muse flips `draft = false`, runs the checker again so the post is fully validated, then flips it back to `true` before pushing the draft. The draft commit goes up through the API. Publishing is a separate, explicit step: I say publish, Muse flips the flag for real, pushes again, and verifies the live page returns 200, the og:image URL returns 200, the post appears on the homepage, and the live paragraph count matches the source. That last check exists because Hugo folds single newlines into one paragraph, and a body written without blank lines between paragraphs once rendered as a single wall of text that the validator did not catch.

## The template repo

A manual describes the setup, but nobody should retype four skills and two helper scripts from a blog article. So the machinery lives in its own repo: [robertluwang/muse-blog-pipeline-template](https://github.com/robertluwang/muse-blog-pipeline-template). It contains the four skills generalised to placeholders, the GitHub connector doc with `gh_api_push.py` and `gh_pat_check.py`, a minimal example Hugo blog with the three scripts and CI workflow, sample `AGENTS.md` and memory entries, and a `SETUP.md` that walks the whole rebuild. Neither of my real blogs is in it; the example blog is a skeleton with one demo draft.

With the template public, the bootstrap prompt shrinks to pointing Muse at it:

```text
Clone https://github.com/robertluwang/muse-blog-pipeline-template into
~/pdata/github/ and read its README.md and SETUP.md. Then set up my
blog pipeline from it: install the four skills from skills/, adapting
placeholders to my repos (tech: YOUR_TECH_REPO, personal:
YOUR_PERSONAL_REPO), clone both blog repos into ~/pdata/github/, and
set up the custom GitHub connector from connector/. I will enter a
fine-grained PAT scoped to only those two repos, contents read/write,
through the Secure Vault. Never ask me to paste it in chat. Verify the
scope, including that an unselected private repo returns 404. Finish
by scaffolding one demo draft, auditing its banner, running
check-posts.sh fully checked, and pushing the draft through the
GitHub API. Do not publish anything until I say publish.
```

That prompt rebuilds the machinery in one sitting, minus the judgment. The judgment accumulates the way it did the first time: one post, one mistake, one line added to a skill so the mistake cannot repeat quietly. My pipeline feels smooth today because October and November were not. The template carries the scripts, the skills, the narrow token, and the publish gate. Everything else, I can rebuild.

[![Buy Me A Coffee](https://cdn.buymeacoffee.com/buttons/v2/default-yellow.png)](https://buymeacoffee.com/robertluwang)
