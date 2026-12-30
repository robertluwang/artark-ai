+++
date = '2026-12-30T00:23:00-05:00'
draft = false
title = 'Build BaoCut on an Intel Mac, Step by Step'
tags = ['baocut', 'macos', 'intel', 'video-editing', 'ffmpeg']

[params.cover]
  image = "banner.png"
  alt = "Build BaoCut on an Intel Mac, Step by Step"
  relative = true
+++

BaoCut's public macOS release is Apple Silicon only. If your Mac is Intel, there is no download waiting for you. You build the app yourself from source, using the repo's Intel packaging option. I did this on an Intel Mac running macOS 15.8.5 with 16 GB of RAM, and the result was a working local app: BaoCut 3.26.0, built from source commit `d86312109da5b856e9742883b887f35862037e38`, with the extracted app, worker startup, CLI, WASM, and font checks all passing. This post walks through the same build in order. Each step ends with a check, so you know it worked before you move on.

Two things to know before you start. First, an Intel build sits outside BaoCut's release validation, so treat it as a local build you maintain yourself. Second, the first build is slow and hungry. My machine had about 100 GB free before I started, and the first Cargo build downloads and compiles a long list of dependencies. Later builds are much quicker.

The versions in this post are the ones I tested: Command Line Tools 16.4, Node.js 24.24.0, CMake 4.5.2, and Rust 1.101.0. BaoCut also accepts Node 22.23.4 or newer, 24.22.1 or newer, or 26.12.1 or newer, and its Mac app package needs macOS 14 or later. I pinned the Node 24 line because that is what I ran.

## Step 1: Prepare the macOS developer tools

The Intel build needs the Command Line Tools, a C++ compiler, CMake, Rust, Node.js, and the Rust WASM target. It does not need the full Xcode Metal compiler, because the Apple Silicon MLX and Core ML path is not part of this build.

If the Command Line Tools are not installed yet, request them first:

```bash
xcode-select --install
```

Then check where you stand:

```bash
sw_vers
uname -m
df -h /
xcode-select -p
```

You want `uname -m` to say `x86_64`. That one line confirms you are really on Intel, and everything after this assumes it.

Next, check for a Command Line Tools update:

```bash
softwareupdate --list
```

On my Mac, version 16.4 was available, and I installed it like this:

```bash
sudo softwareupdate --install 'Command Line Tools for Xcode-16.4' --agree-to-license
sudo xcode-select --switch /Library/Developer/CommandLineTools
```

One warning from my machine. Homebrew on this Intel setup said x86_64 is Tier 3 and stopped, because the installed full Xcode was 14.2. Updating the Command Line Tools alone did not satisfy Homebrew's full-Xcode check. That is why the next step installs the toolchain directly into my home folder and skips Homebrew. If Homebrew works on your machine, it can install Node, CMake, and FFmpeg for you. You still need the Rust WASM target either way.

Check: `xcode-select -p` prints `/Library/Developer/CommandLineTools`.

## Step 2: Install a user-local toolchain

I kept the tools under `~/.local/opt`, so nothing here needs admin rights and nothing fights with older installs. Rustup uses its standard `~/.cargo` and `~/.rustup` folders.

```bash
mkdir -p "$HOME/.local/opt" "$HOME/.local/bin" /private/tmp/baocut-tools
curl -fL https://nodejs.org/dist/v24.24.0/node-v24.24.0-darwin-x64.tar.gz -o /private/tmp/baocut-tools/node.tar.gz
tar -xzf /private/tmp/baocut-tools/node.tar.gz -C "$HOME/.local/opt"
curl -fL https://github.com/Kitware/CMake/releases/download/v4.5.2/cmake-4.5.2-macos-universal.tar.gz -o /private/tmp/baocut-tools/cmake.tar.gz
tar -xzf /private/tmp/baocut-tools/cmake.tar.gz -C "$HOME/.local/opt"
curl -fL https://static.rust-lang.org/rustup/dist/x86_64-apple-darwin/rustup-init -o /private/tmp/baocut-tools/rustup-init
chmod +x /private/tmp/baocut-tools/rustup-init
/private/tmp/baocut-tools/rustup-init -y --no-modify-path --profile minimal
. "$HOME/.cargo/env"
rustup default stable
rustup target add wasm32-unknown-unknown
```

If Rust is already on your machine, rustup updates the existing stable toolchain instead of starting over. The `--no-modify-path` flag keeps rustup out of your shell startup files. You set the path yourself, per build shell, which keeps the setup contained:

```bash
export PATH="$HOME/.local/opt/node-v24.24.0-darwin-x64/bin:$HOME/.local/opt/cmake-4.5.2-macos-universal/CMake.app/Contents/bin:$HOME/.cargo/bin:$HOME/.local/bin:$PATH"
export DEVELOPER_DIR=/Library/Developer/CommandLineTools
```

Run those two exports in every new terminal you build from. Forgetting them is the most common way this build goes sideways, because the shell quietly picks up an older Node from somewhere else.

Check the versions and the WASM target:

```bash
node --version
npm --version
cmake --version
rustc --version
cargo --version
rustup target list --installed
```

You want Node to report v24.24.0, CMake to report 4.5.2, and `wasm32-unknown-unknown` to appear in the installed target list.

## Step 3: Get the source

For a fresh clone:

```bash
mkdir -p "$HOME/dev/github"
git clone git@github.com:JimLiu/baocut.git "$HOME/dev/github/baocut"
cd "$HOME/dev/github/baocut"
```

If you already have a checkout, go to its real repo root and look at its state before building:

```bash
git rev-parse --show-toplevel
git status --short
```

This matters because the packaging script in Step 6 requires a clean, committed source tree. If `git status` shows changes you care about, commit them or set them aside properly. Do not throw away your own work just to make the script happy.

Check: `git status --short` prints nothing.

## Step 4: Set the Intel compiler environment

On my Command Line Tools 16.4 install, CMake could not find the C++ standard header `array` unless I pointed it at the SDK header folder directly. Set this in the same shell as the PATH exports from Step 2, and keep it set for both setup and packaging:

```bash
export CPLUS_INCLUDE_PATH=/Library/Developer/CommandLineTools/SDKs/MacOSX.sdk/usr/include/c++/v1
```

Check that the header is really there:

```bash
ls /Library/Developer/CommandLineTools/SDKs/MacOSX.sdk/usr/include/c++/v1/array
```

If that file exists and the export is set, the missing-header error stays away.

## Step 5: Install dependencies and build the source components

From the repo root, with the PATH and compiler variables from Steps 2 and 4 still set:

```bash
npm ci
npm run doctor
npm run setup
```

`npm ci` installs the exact dependency versions from the lockfile. `npm run doctor` checks your environment before you spend time compiling, so read its output instead of scrolling past it. `npm run setup` builds the native workers and the WASM parts, then fetches BaoCut's pinned audio.cpp engine.

One Intel detail shows up here. Setup skips the LiteRT-LM runtime, because BaoCut does not ship that runtime for Intel macOS. That is expected. It is also the reason semantic search does not work in this build, which I come back to near the end.

If you want an editable development launch instead of a packaged app, that is:

```bash
npm run dev
```

There is also `npm run dev:lite`, which skips the native workers and WASM. On a fresh checkout that is not a full video editing and export setup, so do not judge the build by the lite mode.

Check: `npm run doctor` passes, and `npm run setup` finishes without errors.

## Step 6: Build the local Intel app package

Still from the repo root, use the Intel target and a fresh output folder:

```bash
npm run package:mac -- --local --target x86_64-apple-darwin --out /private/tmp/baocut-mac-intel
```

The script rebuilds the desktop app, the web app, and the release workers. For Intel it selects the x86_64 Electron build, candle, and whisper.cpp. Whisper uses the Metal backend when the GPU supports it and falls back to CPU when it does not.

Be clear about what this package is. It is ad hoc signed and not notarized, and it does not create a public update feed. It is a local build for your own machine.

The first release-mode worker build takes several minutes. When it finishes, you should have:

- The app bundle at `/private/tmp/baocut-mac-intel/mac/BaoCut.app`
- A verified extracted app at `/private/tmp/baocut-mac-intel/verified-extraction/BaoCut.app`
- A DMG and a ZIP in `/private/tmp/baocut-mac-intel/`
- A package report at `/private/tmp/baocut-mac-intel/app-release.json`

The packaging command checks the extracted app, the native worker handshakes, the bundled CLI, the WASM, and the fonts. My run passed with no package problems.

If you package again later, use a new empty output path. The script refuses a non-empty output folder, and emptying the old one without saving the artifacts you need is an easy way to lose a good build.

Check: the verified extraction folder exists, and the package report shows no problems.

## Step 7: Install and launch the app

Quit any older BaoCut app first. Then install the verified bundle, not the one in the `mac` folder:

```bash
ditto /private/tmp/baocut-mac-intel/verified-extraction/BaoCut.app /Applications/BaoCut.app
open /Applications/BaoCut.app
```

Because this is a local ad hoc-signed build, macOS may show a security prompt on first launch. If it does, open the app from Finder with the Open action and read the prompt before you confirm.

Then register the terminal command and check the app from the shell:

```bash
/Applications/BaoCut.app/Contents/MacOS/baocut-cli cli install
baocut status
```

The CLI installer creates `~/.local/bin/baocut` and tells you whether `~/.local/bin` is on your PATH. If the terminal cannot find `baocut`, open a new terminal window, or add `~/.local/bin` to your PATH.

Check: `baocut status` answers, and the app opens from `/Applications`.

## Step 8: Install FFmpeg and ffprobe

FFmpeg and ffprobe are not bundled with BaoCut, and the app needs them. The FFmpeg download page links to Evermeet's static macOS Intel builds. I tested the 9.1 release binaries:

```bash
mkdir -p "$HOME/.local/opt/ffmpeg-9.1/bin" "$HOME/.local/bin" /private/tmp/baocut-ffmpeg-install
curl -fL https://evermeet.cx/ffmpeg/ffmpeg-9.1.zip -o /private/tmp/baocut-ffmpeg-install/ffmpeg.zip
curl -fL https://evermeet.cx/ffprobe/ffprobe-9.1.zip -o /private/tmp/baocut-ffmpeg-install/ffprobe.zip
unzip -o /private/tmp/baocut-ffmpeg-install/ffmpeg.zip -d "$HOME/.local/opt/ffmpeg-9.1/bin"
unzip -o /private/tmp/baocut-ffmpeg-install/ffprobe.zip -d "$HOME/.local/opt/ffmpeg-9.1/bin"
ln -sfn ../opt/ffmpeg-9.1/bin/ffmpeg "$HOME/.local/bin/ffmpeg"
ln -sfn ../opt/ffmpeg-9.1/bin/ffprobe "$HOME/.local/bin/ffprobe"
chmod +x "$HOME/.local/opt/ffmpeg-9.1/bin/ffmpeg" "$HOME/.local/opt/ffmpeg-9.1/bin/ffprobe"
```

The real binaries live under `~/.local/opt/ffmpeg-9.1/bin`, and `~/.local/bin` holds links to them. BaoCut finds FFmpeg through your PATH, so `~/.local/bin` needs to be on the login shell PATH, not only in your build terminal.

Check both binaries:

```bash
file "$HOME/.local/bin/ffmpeg" "$HOME/.local/bin/ffprobe"
ffmpeg -version
ffprobe -version
node tools/dev-check.mjs
```

Run that last command from the repo root. On my machine both tools reported OK, and `file` confirmed they are Intel binaries. If BaoCut was already open while you installed FFmpeg, quit and reopen it. The long-running video engine keeps the tool paths it resolved at startup, so it will not notice the new binaries until it restarts. If you prefer explicit paths over PATH lookup, the runtime also accepts `BAOCUT_FFMPEG` and `BAOCUT_FFPROBE` as environment variables pointing at the executables.

## What Intel does not get

The app works, but it is not the Apple Silicon build with a different label. Plan around these limits:

- The packaged Intel worker uses candle CPU inference and whisper.cpp. There is no MLX or Core ML path.
- Whisper may use Metal on a compatible Intel GPU. Everything else local is CPU-bound, so it is slower.
- Semantic search is unsupported on Intel, because LiteRT-LM has no Intel Mac runtime in this build. Space search falls back to literal text. Meaning-based visual search, topic selection, and approximate translation-memory matches are unavailable.
- Local image models are large and may not fit comfortably in 16 GB of RAM. Local music generation runs through audio.cpp on Intel, but the available music models can need high peak memory and run slowly on CPU.
- Online image and speech providers avoid local model downloads once you configure credentials. BaoCut does not currently expose an online music-generation provider, so generate music elsewhere and import the audio.
- A source build installs no model weights. Speech, image, embedding, and music models are separate, optional downloads.

None of that stopped the build from being useful on my machine. It does mean you should pick local models with the CPU and the memory in mind, and lean on online providers for the heavy parts when that suits the job.

## When something breaks

A few failures came up on my machine or follow directly from the checks above:

- Homebrew says Xcode is too old. That was Xcode 14.2 on my machine, even with Command Line Tools 16.4 installed. Use the direct Node, CMake, and Rustup installs from Step 2, or upgrade the full Xcode app before trying Homebrew again.
- The C++ header `array` is missing. Set `CPLUS_INCLUDE_PATH` from Step 4 and make sure `DEVELOPER_DIR` points at `/Library/Developer/CommandLineTools`.
- Doctor rejects Node. Check which Node your shell is really running with `which node` and `node --version`. The Node 24 folder from Step 2 has to come before older Node installs in PATH.
- Rust says `wasm32-unknown-unknown` is missing. Run `rustup target add wasm32-unknown-unknown` again.
- The package command refuses to run. It checks for a clean source tree and an empty output folder. Review `git status`, keep the changes and artifacts that matter, and package into a new folder.
- BaoCut cannot find FFmpeg after install. Confirm `~/.local/bin` is on the login shell PATH, run `ffmpeg -version` and `ffprobe -version` in a fresh terminal, then restart BaoCut.
- Semantic search setup says this computer cannot run the models. That is the Intel platform limit, not a failed download. EmbeddingGemma and LiteRT semantic search are registered only for Apple Silicon macOS and Windows x64 in the current source.

That is the whole route: current Command Line Tools, a user-local toolchain, the compiler header path, setup, the Intel package target, the verified bundle into `/Applications`, and Intel FFmpeg on PATH. An older Intel Mac still has a working BaoCut at the end of it, with honest limits on the local AI features.

## References

- [BaoCut on an Intel Mac: End-to-End Build Guide](https://github.com/robertluwang/hands-on-ai/blob/main/video/baocut-intel-macos-master-guide.md), the full guide this post is based on
- [BaoCut source](https://github.com/JimLiu/baocut)
- [FFmpeg downloads](https://www.ffmpeg.org/download.html)
- [Evermeet FFmpeg builds for macOS x86_64](https://evermeet.cx/ffmpeg/)

[![Buy Me A Coffee](https://cdn.buymeacoffee.com/buttons/v2/default-yellow.png)](https://buymeacoffee.com/robertluwang)
