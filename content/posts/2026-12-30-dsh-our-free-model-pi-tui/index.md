+++
date = '2026-12-30T08:51:09-05:00'
draft = true
title = 'Test Free Models in DSH pi-tui, Step by Step'
tags = ['dsh', 'pi-tui', 'free-models', 'opencode', 'kilo']

[params.cover]
  image = "banner.png"
  alt = "Test Free Models in DSH pi-tui, Step by Step"
  relative = true
+++

I tested `@ebony-vinyl/dsh-our-free-model` in `dsh pi-tui` on December 30, 2026, on an Intel Mac running macOS 15.8.5. The plugin installed cleanly and added a long list of keyless free models to the model picker. Then reality showed up in two layers. The OpenCode free models first needed a local Bun binary, and after I installed Bun they hit a per-IP rate limit that was already spent. The Kilo free models in the same provider group worked. I finished the test by uninstalling the plugin and Bun, and putting my default model back where it started.

This post is the route I took, in order, with a check at the end of each step. My setup at the time: `dsh` 0.3.0-rc.5, the `pi-tui` profile with `@xmoon76/dsh-pi-tui` 0.7.0 and `dsh-web-search-plugin` 0.8.1-rc.2, daemon on port 3081, and the plugin at `^3.2.9`. No proxy was configured on the machine.

## What the plugin adds

The plugin registers two providers in DSH: **Our Free Model** and **Our Free Model · region-limited**. Behind those names sit a few different lanes. The two I exercised were both keyless:

- OpenCode anonymous free lane: 10 models, one shared quota counted per egress IP, and inference requests need a local Bun binary.
- Kilo free pool: 14 models through `https://ai-gateway.kilo.ai/api/v1`, no Bun needed.

There are other channels in the package, such as an EAC free channel that needs GitHub auth and a repo star, account channels that reuse local client logins, and aggregate channels for your own API keys. I did not test those.

One limit to know before you start: the plugin's settings console is web only. In pi-tui you get the models in `/model` and whatever config keys DSH surfaces generically. If you want the console, install the same package into the `web` profile and run `dsh web`. Both profiles share the data folder at `~/.dsh/our-free-model`.

## Step 1: Install the scoped package into pi-tui

Use the scoped name. The package README warns against the bare name `dsh-our-free-model`, which is a third-party modified package without the signature-manifest verification or in-app upgrade.

```bash
dsh plugin --profile pi-tui add @ebony-vinyl/dsh-our-free-model
```

`dsh plugin` forwards to `pnpm` inside the profile directory and maintains the `dsh.profile.bundles` list for you. After the install, `~/.dsh/profiles/pi-tui/package.json` should carry the dependency and the bundle entry:

```json
{
  "dependencies": {
    "@ebony-vinyl/dsh-our-free-model": "^3.2.9",
    "@xmoon76/dsh-pi-tui": "0.7.0",
    "dsh-web-search-plugin": "0.8.1-rc.2"
  },
  "dsh": {
    "profile": {
      "bundles": [
        "@deepseek-ai/dsh-base",
        "@xmoon76/dsh-pi-tui",
        "dsh-web-search-plugin",
        "@ebony-vinyl/dsh-our-free-model"
      ]
    }
  }
}
```

Check: `dsh --profile pi-tui --dump-config | grep -n -B2 -A8 our-free-model` shows the inserted row with `id: our-free-model` and `nativeCandidate: auto`. That dump is the composed config the host will actually load, built from each bundle in order, then `cordis.patch.yml`, then any `--patch` overlays. Note that `cordis.yml` in the profile is always `[]`. The file you edit by hand is `cordis.patch.yml`.

## Step 2: Restart the daemon, not just the TUI

Installing the files is not enough. On my machine the pi-tui daemon had started before the plugin landed, so the running host had never loaded it. In the TUI, `/exit` only detaches the client. The daemon host keeps running.

```bash
dsh --profile pi-tui daemon restart
dsh --profile pi-tui
```

A restart may interrupt running sessions or jobs, and DSH prints a warning about that. The same rule applies after removing a plugin later.

Check: `dsh --profile pi-tui daemon status` reports `host=ready` with a pid and `port=3081`.

## Step 3: Pick a model in /model

In the TUI, type `/model`, choose **Our Free Model**, and pick a model. For the keyless lanes that is the whole usage flow. There is no API key to paste.

One side effect is worth knowing now, because it matters at uninstall time. Choosing a default through `/model` rewrites the `agent-default-model` block in `~/.dsh/profiles/pi-tui/cordis.patch.yml`. Mine started as:

```yaml
- id: agent-default-model
  name: "@deepseek-ai/dsh-agent-default-model"
  config:
    provider: openrouter
    model: openrouter/free
    reasoningEffort: off
```

After I picked a free model it had changed to `provider: our-free-model`, `model: scaledown/toolcall:free`, and `reasoningEffort: balanced`. Nothing reverts that for you when the plugin goes away.

Check: the model you picked answers a short prompt, or fails with one of the two errors in the next steps. Both errors are informative, so do not stop at the first one.

## Step 4: Fix the Bun error on the OpenCode lane

My first OpenCode model failed with a truncated transport error in the TUI:

```text
Error [error] — TRANSPORT: OpenCode 免费车道推理需要本…
```

The full message in the plugin source says OpenCode free-lane inference needs a local Bun: install Bun, or point `OUR_FREE_MODEL_BUN` at a Bun executable. The reason is narrow. Only inference POSTs to `opencode.ai` use a special transport, because the upstream fingerprints the client and Node's `fetch` is not an acceptable substitute. Listing reads can still ride Node. The plugin looks for a real native Bun binary through `OUR_FREE_MODEL_BUN`, `~/.bun/bin/bun`, package-manager locations, PATH, and the usual macOS prefixes. A shell shim does not pass.

Bun was not installed on my machine. Homebrew went first and failed:

```bash
HOMEBREW_NO_AUTO_UPDATE=1 brew install bun
```

Homebrew 7.0.24 had no usable bottle for this configuration, fell back to a source build, and stopped on the old full Xcode: `Error: Xcode 14.2 at /Applications/Xcode.app is below the minimum supported version.` Nothing was installed.

The npm route worked because it ships a prebuilt native binary:

```bash
npm i -g bun
bun --version
```

That gave me Bun 1.5.0, with the binary in my npm global bin, which sits first on the daemon's PATH and is therefore auto-detected. I verified detection with the plugin's own resolver instead of guessing:

```bash
cd ~/.dsh/profiles/pi-tui/node_modules/@ebony-vinyl/dsh-our-free-model
node -e "import('./src/bun-fetch.js').then(m=>console.log('bun found:', m.findBunExecutable()))"
```

Then I restarted the daemon and retried in pi-tui. If you cannot install Bun, the two fallbacks are `OUR_FREE_MODEL_BUN=/abs/path/to/bun` in the daemon environment, or `OUR_FREE_MODEL_FREE_TRANSPORT=node` for the legacy Node transport. I did not test the legacy transport, and the upstream fingerprinting makes rejection likely.

Check: the resolver prints a real Bun path, and the transport error is gone. What replaced it on my machine was the next error.

## Step 5: Read the rate limit correctly, then use Kilo

With Bun in place, most OpenCode models answered:

```text
Error [error] — RATE_LIMIT: Free usage limit reached. …
```

This one is not a local bug. The 10 OpenCode anonymous models share a single quota counted per egress IP. My IP had already exhausted it, so every request got a 429 with a multi-hour `Retry-After`. Switching between the 10 models does not help. Same lane, same counter. The plugin also refuses to auto-retry this code on purpose, because retrying turned every quota wall into three walls.

The plugin's own stats made the split plain. In `~/.dsh/our-free-model/stats.json` for that day, `muse-ember-1.1-free` failed 4 of 4 calls, `big-pickle` failed 5 of 5, and `nemotron-3.5-super-vl-free` failed its only call. The Kilo model `scaledown/toolcall:free` went 6 for 6. The lane itself was healthy. Only the per-IP quota was spent.

The working path is the Kilo pool, in the same provider group. In `/model`, pick a name that starts with `Kilo`. The safest single pick is `kilo-auto/free`, which auto-routes across Kilo free models. Others I saw in the catalog include `openrouter/free`, `upstage/solar-mini-4-5-free`, `nvidia/nemotron-3.5-super-vl:free`, and `liquid/lfm-3-1.7b:free`, 14 rows in total.

I also verified the Kilo endpoint directly, keyless, from the same machine:

```bash
curl -sS -m 60 -X POST https://ai-gateway.kilo.ai/api/v1/chat/completions \
  -H 'content-type: application/json' \
  -H 'http-referer: https://kilo.ai/' \
  -H 'x-title: Our Free Model' \
  -H 'user-agent: dsh-our-free-model' \
  -d '{"model":"upstage/solar-mini-4-5-free","messages":[{"role":"user","content":"Reply with OK"}],"max_tokens":16,"stream":false}'
```

`kilo-auto/free`, `upstage/solar-mini-4-5-free`, `liquid/lfm-3-1.7b:free`, and `openrouter/free` all returned HTTP 200. One caution on reading results like this: with `max_tokens: 16`, some reasoning models return HTTP 200 with `content: null` because the whole budget went to reasoning tokens. That is a token-budget artifact, not a failure.

Check: a `Kilo …` model answers in pi-tui, and `stats.json` shows its calls succeeding while the OpenCode rows keep failing. That combination confirms the quota story.

## Getting the OpenCode models back

The only lever is a different egress IP for that lane. The plugin supports lane exits in `~/.dsh/our-free-model/settings.json` through `freeLane.proxies`, `freeLane.proxyUrl`, and `freeLane.maxTries`. Entries are `http`, `https`, or `socks5` proxy URLs. Appending `#pool`, or prefixing `pool+`, marks a rotating-pool endpoint that changes IP per connection. Global egress settings can carry the traffic too, either a client proxy address or a subscription mode where the plugin spawns `mihomo`. My machine had no proxy app and no env proxy, so I could not test any of this. Without a proxy, the options are to wait out the `Retry-After` window or use Kilo models.

Do not count on the shipped combo either. The default `combo:recommended-free` listed `deepseek-v4.1-flash-free`, `glm-5.3-flash-free`, and `space-bunny-free`. In my catalog the last two were absent, and the first sits on the rate-limited OpenCode lane. Rewriting the combo to Kilo models would fix it, but I was uninstalling, so I left it alone.

Free also does not mean private. Upstreams may rate-limit, charge, or delist models at any time, and Kilo free-pool prompts may be logged by the upstream provider to improve its services. Keep passwords, keys, and confidential material out of free lanes.

## Step 6: Uninstall cleanly

I removed the plugin at the end of the test. The full sequence, in order:

```bash
dsh plugin --profile pi-tui remove @ebony-vinyl/dsh-our-free-model
```

That removed the dependency, the bundle entry, the package under `node_modules`, and the lockfile entry. Then I reverted the persisted default model in `~/.dsh/profiles/pi-tui/cordis.patch.yml` back to `provider: openrouter`, `model: openrouter/free`, and `reasoningEffort: off`, deleted the plugin data, and restarted the daemon to unload it:

```bash
rm -rf ~/.dsh/our-free-model
dsh --profile pi-tui daemon restart
```

Bun had been installed only for this plugin, so it went too:

```bash
npm uninstall -g bun
```

Check: all four of these come back empty.

```bash
dsh --profile pi-tui --dump-config | grep -c -i our-free-model
grep -rn "our-free-model\|ebony" \
  ~/.dsh/profiles/pi-tui/package.json \
  ~/.dsh/profiles/pi-tui/cordis.patch.yml \
  ~/.dsh/profiles/pi-tui/pnpm-lock.yaml
ls -d ~/.dsh/our-free-model
which bun
```

On my machine the count was 0, the grep found no matches, the data folder was gone, and `bun --version` answered command not found. The profile was back to `@xmoon76/dsh-pi-tui@0.7.0` and `dsh-web-search-plugin@0.8.1-rc.2`, with `openrouter/free` as the default model and the daemon running.

## What I took from the test

The plugin itself did its job. It installed cleanly, registered its providers, and told the truth in its stats file. The two failures were both upstream facts: OpenCode inference needs a native Bun binary, and its anonymous quota is per IP and shared across all 10 models. On an Intel Mac where Homebrew wants a source build, `npm i -g bun` is the short path to a working Bun. And when the OpenCode lane is burned, the Kilo models in the same picker are the practical keyless option, with `kilo-auto/free` as the default pick.

If you try it, restart the daemon after every plugin add or remove, check `--dump-config` to see what will load, and remember that `/model` writes your choice into `cordis.patch.yml`. That last one is the step people forget on the way out.

## References

- [Testing `@ebony-vinyl/dsh-our-free-model` (OFM) in `dsh pi-tui`](https://github.com/robertluwang/hands-on-ai/blob/main/dsh/dsh-our-free-model-test-guide.md), the full guide this post is based on
- [Bun](https://bun.sh)

[![Buy Me A Coffee](https://cdn.buymeacoffee.com/buttons/v2/default-yellow.png)](https://buymeacoffee.com/robertluwang)
