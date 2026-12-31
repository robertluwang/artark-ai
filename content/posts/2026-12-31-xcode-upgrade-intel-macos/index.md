+++
date = '2026-12-31T08:01:20-05:00'
draft = false
title = 'Upgrade Xcode on an Intel Mac, Step by Step'
tags = ['xcode', 'macos', 'intel-mac', 'ios-simulator', 'developer-tools']

[params.cover]
  image = "banner.jpg"
  alt = "Upgrade Xcode on an Intel Mac, Step by Step"
  relative = true
+++

I upgraded Xcode from 14.2 to 26.3 on my Intel Mac on December 30, 2026. The machine runs macOS 15.8.5 (build 24H350), with 16 GB of RAM and about 70 GB free before I started. The short version is that Xcode 26.3 is the last release this Mac can run, the Universal build is the one to download, and the simulator works fine once you survive its first boot. This post is the route I took, in order, with a check at the end of each step.

My starting point was a split setup. Xcode 14.2 (14C18) sat in `/Applications`, but `xcode-select` pointed at Command Line Tools 16.4, so `xcodebuild` failed with an error saying it requires Xcode, and `xcrun simctl` was not found at all. The default Swift was 6.1.2 from the Command Line Tools, the default macOS SDK was 15.5, and there were no usable iOS, watchOS, or tvOS SDKs. Homebrew had also started refusing work because its Intel check found Xcode 14.2 where it wanted 26.3.

## Step 1: Check where you stand

Run the audit first, before downloading anything. It tells you which developer directory is active and whether the old Xcode still works when you point at it directly.

```bash
xcode-select -p
xcodebuild -version
ls -la /Applications | grep -i xcode
sw_vers
xcrun --sdk macosx --show-sdk-version
DEVELOPER_DIR=/Applications/Xcode.app/Contents/Developer xcodebuild -version
pkgutil --pkg-info=com.apple.pkg.CLTools_Executables
pkgutil --pkg-info=com.apple.pkg.Xcode
```

On my machine, `xcode-select -p` printed `/Library/Developer/CommandLineTools`, plain `xcodebuild -version` errored, and the same command with `DEVELOPER_DIR` set worked against Xcode 14.2. That combination is the tell: the app is fine, it just is not the active developer directory.

Check: you can name your macOS version, your active developer directory, and the version of the Xcode app already installed.

## Step 2: Pick the right Xcode version

This is the step that decides everything else. Xcode 26.3 (build 17C529) requires macOS Sequoia 15.6 or later, and its Universal build still contains x86_64 code. Xcode 26.4 through 26.6 need macOS 26.2 or later, and the 27.x line needs an even newer macOS and ships arm64 only. So on macOS 15.8.5, 26.3 is the ceiling. Xcode 16.4 also runs, but it is only worth keeping in mind as an older fallback.

Two traps sit here. First, do not let the App Store auto-update Xcode past 26.3 while you stay on macOS 15, because 26.4 and later will not run. Second, Intel Macs do not need a special Intel build. The standard Universal build contains both x86_64 and arm64. Avoid the variant named "Xcode (Apple Silicon)", the file `Xcode_26.3_Apple_silicon.xip`, because that one is arm64 only and useless on this machine.

Check: your target is Xcode 26.3, Universal build, and you know why nothing newer fits.

## Step 3: Download and verify the installer

I downloaded from Apple's developer downloads page, which needs a free Apple ID sign-in, searching for "Xcode 26.3". The direct Apple-hosted file is:

```text
https://download.developer.apple.com/Developer_Tools/Xcode_26.3/Xcode_26.3_Universal.xip
```

The file `Xcode_26.3_Universal.xip` is 2,871,807,039 bytes, about 2.87 GB. I saved it in `~/Downloads` and verified the checksum before expanding it. That takes a minute or two.

```bash
cd ~/Downloads
shasum -a 1 Xcode_26.3_Universal.xip
# cebf05ec2920111830af5e08a45f07961e36bfd6
```

Check: the SHA-1 matches `cebf05ec2920111830af5e08a45f07961e36bfd6`. If it does not match, download again instead of expanding a bad file.

## Step 4: Expand and sanity-check the app

Expand the archive, then look at what came out before it goes anywhere near `/Applications`.

```bash
cd ~/Downloads
xip -x Xcode_26.3_Universal.xip
```

That produces `~/Downloads/Xcode.app`. The `xip` output notes the signing certificate was "Software Update", which is normal. Then the checks:

```bash
defaults read ~/Downloads/Xcode.app/Contents/Info.plist CFBundleShortVersionString
# 26.3
ls ~/Downloads/Xcode.app/Contents/Developer/Platforms
file ~/Downloads/Xcode.app/Contents/MacOS/Xcode
# Mach-O universal binary: x86_64 + arm64
codesign --verify --deep --strict ~/Downloads/Xcode.app
# exit 0
du -sh -A ~/Downloads/Xcode.app
# 11G apparent size
```

The Platforms folder should list ten entries, including `iPhoneOS.platform`, `iPhoneSimulator.platform`, `MacOSX.platform`, `WatchOS.platform`, and `XROS.platform`. Plain `du -sh` reports around 5 GB because of APFS compression, so the `-A` flag is the honest number.

Check: version reads 26.3, the binary is universal with x86_64 in it, and codesign exits clean.

## Step 5: Install alongside the old Xcode

I kept the old app for rollback during verification. Rename it first, move the new one in, fix ownership, then switch the active developer directory, accept the license, and run first launch.

```bash
sudo mv /Applications/Xcode.app /Applications/Xcode-14.2.app
sudo mv ~/Downloads/Xcode.app /Applications/Xcode.app
sudo chown -R root:wheel /Applications/Xcode.app
sudo xcode-select -s /Applications/Xcode.app/Contents/Developer
sudo xcodebuild -license accept
sudo xcodebuild -runFirstLaunch
```

The `sudo` is not optional. A plain rename of the old app failed with `Permission denied` even though `/Applications` is group-writable and my user is an admin. macOS App Management protection blocks renaming root-owned apps. Creating a file in `/Applications` works, moving a root-owned app does not. There is also no uninstaller to run for the old Xcode, and none is needed.

Check: `/Applications/Xcode.app` is the new app owned by `root:wheel`, and `/Applications/Xcode-14.2.app` is still there if you kept it.

## Step 6: Verify the toolchain

Now confirm the command line tools all point at the new Xcode.

```bash
xcode-select -p
xcodebuild -version
xcodebuild -license check
swift --version
clang --version
xcrun --sdk iphoneos --show-sdk-version
xcrun --sdk iphonesimulator --show-sdk-version
xcrun --sdk macosx --show-sdk-version
xcrun --find actool
xcrun --find metal
xcrun --find notarytool
```

My results: `xcode-select -p` printed `/Applications/Xcode.app/Contents/Developer`, `xcodebuild -version` printed Xcode 26.3, build 17C529, Swift reported 6.2.4 targeting x86_64, and clang reported 17.0.0. The iOS, iOS Simulator, and macOS SDKs all read 26.2, and `actool`, `metal`, and `notarytool` all resolved inside the new app. One small oddity: Apple's 26.3 release notes say Swift 6.2.3, but the installed toolchain reports 6.2.4. I trust the binary.

Check: every command above answers from the new Xcode, with no leftover pointer at the Command Line Tools.

## Step 7: Install the iOS simulator runtime

Right after the switchover, `xcrun simctl list runtimes` shows an empty list, and the old iOS 12 to 16.2 device entries show as Unavailable. The iOS 16.2 runtime from Xcode 14.2 is not usable by Xcode 26.3. Download the current runtime from the command line:

```bash
xcodebuild -downloadPlatform iOS > /private/tmp/xcode-ios-runtime-download.log 2>&1
```

Mine pulled the iOS 26.3.1 Universal Simulator (23D8133), 10.47 GB at roughly 8 MB/s, and finished with `EXIT=0` in the log. Universal matters here too, since it includes the x86_64 slice the Intel Mac needs. When it finishes:

```bash
xcrun simctl list runtimes
xcrun simctl list devices available
tail -c 400 /private/tmp/xcode-ios-runtime-download.log
```

I got one runtime, `iOS 26.3 (26.3.1 - 23D8133)`, with default devices including iPhone 17, iPhone 17 Pro, iPhone Air, and several iPads. You can also manage this in Xcode under Settings, then Components, and `xcodebuild -downloadAllPlatforms` exists if you want everything, at a much larger download cost. The first `simctl` run after the upgrade may log a line about CoreSimulator detecting a version change and removing a stale service. That is normal and resolves itself.

Check: `simctl list runtimes` shows the iOS 26.3 runtime and the device list has available iPhone and iPad entries.

## Step 8: Boot the simulator, and expect the first boot to crawl

This is where patience pays. My first boot attempt of a fresh runtime did not reach a booted state in 16 minutes 30 seconds. `bootstatus` ended with a failure status, and the screenshot showed the Apple logo with the progress bar at about half. The device shut down cleanly, and nothing in the CoreSimulator log suggested a crash. The second attempt, against the now-initialized device, booted in under two minutes to a full Home Screen.

```bash
xcrun simctl boot "iPhone 17"
xcrun simctl bootstatus "iPhone 17" -b
xcrun simctl io "iPhone 17" screenshot /private/tmp/iphone17-smoke.png
xcrun simctl shutdown "iPhone 17"
```

The lesson I took from it: the first boot of a fresh runtime is a one-time, expensive initialization, and treating that first `bootstatus` failure as a broken install would have sent me reinstalling things that were fine. Allow a warm-up and a retry. Polling `simctl list devices` and checking for SpringBoard is steadier than trusting `bootstatus -b` alone. On a 4-core, 16 GB machine I also shut the simulator down between runs to give the CPU and RAM back, and keep compile loops on `xcodebuild build`, saving simulator boots for visual checks.

One more GUI quirk: Xcode's Components pane can still offer the iOS 26.3.1 Simulator as not installed even after the command line install. Verify before downloading 10 GB again:

```bash
xcrun simctl runtime list
xcrun simctl list runtimes
du -sh /System/Library/AssetsV2/com_apple_MobileAsset_iOSSimulatorRuntime
mount | grep -i sim
```

If `simctl` shows the runtime as Ready, the asset folder is about 9.7 GB, and the simulator volume is mounted, the runtime is installed whatever the pane says. Quitting and reopening Xcode usually clears the stale prompt.

Check: the simulator reaches the Home Screen, even if the first attempt needed a retry.

## Step 9: Clean up and get the disk space back

Once 26.3 was confirmed working, I removed the old app and the leftovers. This part is optional, and I only did it after the new setup had proven itself.

```bash
sudo rm -rf /Applications/Xcode-14.2.app
xcrun simctl delete unavailable
rm -f ~/Downloads/Xcode_26.3_Universal.xip
rm -rf ~/Library/Developer/Xcode/DerivedData/*
rm -rf ~/Library/Developer/Xcode/iOS\ Device\ Logs/*
rm -rf ~/Library/Caches/com.apple.dt.Xcode
```

That deleted 22 unavailable simulator devices, the 2.7 GB installer, 223 MB of old DerivedData, and the 11 GB old Xcode. I left Command Line Tools 16.4 in place as a fallback, since it is simply no longer the active directory, and I left the simulator runtime and its volume alone.

Then the confusing part: deleting 12 GB and emptying the Trash left free space unchanged at about 42 GiB. Local Time Machine snapshots were still holding the deleted blocks, roughly 73 GB of purgeable space across 16 snapshots. Finder counts that space as available for important usage, `df` does not. Checking and reclaiming it:

```bash
tmutil listlocalsnapshots /
diskutil apfs listSnapshots disk1s1 | grep -E 'Name:|Purgeable:'
df -h / /System/Volumes/Data
sudo tmutil thinlocalsnapshots / 13000000000 4
sudo tmutil thinlocalsnapshots / 40000000000 4
```

The first thin freed exactly the 13 GB I asked for and took snapshots from 16 to 7. The second brought the disk to 96 GiB free, which is 102.9 GB in the decimal numbers Finder shows, with one snapshot left. Thinning deletes the oldest snapshots until the target is freed, and it does not touch live files. While the external backup drive is disconnected, macOS keeps making hourly local snapshots and purgeable space grows again, but it is reclaimed automatically under disk pressure, so I do not plan to manage it by hand.

Check: `df -h` shows the reclaimed space, and the snapshot count is down to what you expect.

## Rollback, if you need it

Pointing back at the Command Line Tools is one command:

```bash
sudo xcode-select -s /Library/Developer/CommandLineTools
```

If you kept the old app, `sudo xcode-select -s /Applications/Xcode-14.2.app/Contents/Developer` switches back to it. I deleted mine, so that route would mean downloading 14.2 again. For a one-off command against a specific Xcode without changing the system setting, the `DEVELOPER_DIR` prefix from Step 1 still works.

## What this does not fix

Xcode 26.3 is the cap for macOS 15.8.5. Anything newer needs macOS 26.2 or later, so this upgrade buys current SDKs, not a future-proof setup. The Apple Intelligence and agentic coding features inside Xcode 26.3 need Apple silicon, so they are not available on this Intel Mac. External command line agents are unaffected. Homebrew's Xcode-version gate is resolved now that 26.3 is active, but Intel x86_64 stays Tier 3 there with limited bottles. And the Command Line Tools alone still cannot build iOS apps, since they carry no iOS SDK, no `xcodebuild`, and no `simctl`. They remain fine for macOS work packaged by its own scripts.

The end state on my machine: Xcode 26.3 active at `/Applications/Xcode.app`, Swift 6.2.4, SDKs at 26.2 across iOS, macOS, tvOS, visionOS, and watchOS, the iOS 26.3.1 simulator booting in a minute or two, and 96 GiB free after cleanup. For an Intel Mac staying on Sequoia, that is as current as it gets, and it is current enough.

## References

- [Xcode Upgrade Master Guide, Intel Mac on macOS 15.8.5](https://github.com/robertluwang/hands-on-ai/blob/main/macos/xcode-upgrade-master-guide.md)
- [Apple Xcode downloads](https://developer.apple.com/download/all/)
- [Xcode 26.3 release notes](https://developer.apple.com/documentation/xcode-release-notes/xcode-26_3-release-notes)
- [Xcode release metadata](https://xcodereleases.com/)

[![Buy Me A Coffee](https://cdn.buymeacoffee.com/buttons/v2/default-yellow.png)](https://buymeacoffee.com/robertluwang)
