+++
date = '2026-12-31T09:09:42-05:00'
draft = false
title = 'Move an External SSD from exFAT to APFS, Step by Step'
tags = ['macos', 'apfs', 'external-ssd', 'samsung-t9', 'backup']

[params.cover]
  image = "banner.jpg"
  alt = "Move an External SSD from exFAT to APFS, Step by Step"
  relative = true
+++

I migrated my 4 TB Samsung T9 from exFAT to APFS on December 31, 2026, on my Intel Mac running macOS 15.8.5. The volume kept its name and mount path, `/Volumes/T9`, so nothing that pointed at the drive broke. There is no in-place conversion for this. The route is backup, verify, erase, verify, restore, fix metadata, then validate, and the erase step destroys everything on the disk. This post is that route in order, with a check at the end of each step.

Two placeholders run through the commands. `diskX` stands for the whole-disk identifier that `diskutil list` shows on your machine, and `/Volumes/Backup` is the backup volume. Disk numbers change between reboots and when drives are plugged in, so confirm the real identifier before any erase command. Never run `diskutil eraseDisk` until the backup is verified and the target disk is confirmed.

## Why I bothered

exFAT is an interchange filesystem built for SD cards, cameras, and moving files between Windows and macOS. Large files are not the problem, since exFAT handles files well over 4 GB. The problem is metadata. exFAT has no journaling, so an unplug or a kernel panic mid-write can corrupt directories. It stores no permissions or ownership, supports no symlinks or hard links, keeps extended attributes in `._*` AppleDouble sidecar files, and has no sparse files, clones, snapshots, or native encryption. Time Machine does not support it and Spotlight is limited on it.

That list lands on my three uses for the drive. Xcode work is full of symlinks and executable bits, and DerivedData, simulator runtimes, and code-signed bundles lean on symlinks and xattrs, which on exFAT cause failed builds, signing errors, and stray `._*` files. Final Cut Pro libraries require APFS or HFS+, not exFAT. VM bundles need sparse files and permissions, and on exFAT a thin-provisioned disk can inflate to full size while snapshots fail.

APFS fixes the filesystem side of all three. It does not fix USB. The drive stays slower than the internal NVMe, easier to disconnect by accident, and the right split after the migration is project source, footage, exports, and archives on the T9, with DerivedData, simulator data, editor caches, and scratch space on the internal disk.

Check: you can name what exFAT is costing you. If the drive only moves files between Windows and macOS, leave it on exFAT.

## Step 1: Preflight

Plan enough uninterrupted time for roughly two full copies plus verification, and keep the Mac on power. Running `caffeinate -dimsu` in a second Terminal tab prevents sleep during the long copies.

```bash
df -h /Volumes/T9 /Volumes/Backup
diskutil list external
diskutil info /Volumes/T9 | grep -E 'Device Identifier|Parent Whole Disk|File System Personality|Protocol|Disk Size|Volume Free Space'
```

Confirm the backup destination has more free space than the T9 currently uses, and confirm the backup path is not on the T9 itself. Backing up to the same disk you are about to erase destroys the backup. The backup destination should be APFS or HFS+, and the internal Mac volume already is APFS. Quit Xcode, editors, VMs, Docker or OrbStack, and any Terminal window sitting in a directory under `/Volumes/T9`.

Check: the backup volume has room, it is a different disk from the T9, and nothing is writing to the T9.

## Step 2: Back up the drive

I used `rsync` because it shows progress and resumes. If the copy is interrupted, rerun the same command until it exits with status 0. The built-in macOS 15 `rsync`, openrsync, supports these flags.

```bash
mkdir -p /Volumes/Backup/ssd-backup

rsync -av --progress \
  --exclude '.Spotlight-V100' \
  --exclude '.fseventsd' \
  --exclude '.Trashes' \
  /Volumes/T9/ /Volumes/Backup/ssd-backup/
```

The trailing slash on the source copies the contents of the T9, not a `T9` folder inside the backup. The three excluded system folders do not need backing up. Finder or `ditto` also work, but neither resumes as cleanly.

Check: `rsync` exits with status 0. Treat the reported size as accounting, not proof. The next step is the proof.

## Step 3: Verify the backup before erasing anything

Compare sizes, compare file counts, and run a dry-run diff that should list nothing missing.

```bash
du -sh /Volumes/T9 /Volumes/Backup/ssd-backup

count_files() {
  find "$1" -type f \
    ! -path '*/.Spotlight-V100/*' \
    ! -path '*/.fseventsd/*' \
    ! -path '*/.Trashes/*' \
    ! -name '._*' ! -name '.DS_Store' | wc -l
}
count_files /Volumes/T9
count_files /Volumes/Backup/ssd-backup

rsync -avn \
  --exclude '.Spotlight-V100' \
  --exclude '.fseventsd' \
  --exclude '.Trashes' \
  /Volumes/T9/ /Volumes/Backup/ssd-backup/
```

Sizes should be close, with small differences from unit rounding, block accounting, and `._*` stubs. Investigate any large gap. File counts should match once the excluded system folders and metadata stubs are out of the count. I also open or play a few large or important files from the backup itself as a spot check. Treat size comparisons loosely in general, since `du`, `df`, Finder, and decimal versus binary units all report differently.

Check: counts match, the dry run lists nothing missing, and sample files open from the backup. Do not continue until this passes. This backup is also the rollback plan.

## Step 4: Confirm the target disk

Run the identification commands again right before the erase, not from memory.

```bash
diskutil list external
diskutil info /Volumes/T9 | grep -E 'Device Identifier|Parent Whole Disk|File System Personality|Protocol|Disk Size|Volume Free Space'
```

The shape to expect: `Device Identifier` is the external volume's partition, a slice such as `diskXs2` in a typical GPT layout. `Parent Whole Disk` is the whole-disk identifier, `diskX`, and that is the one the erase command takes. `File System Personality` reads `ExFAT` and `Protocol` reads `USB`. Match the name, the size, and the parent whole disk. If the identifier is not the drive you intend to erase, stop.

Check: you have the whole-disk identifier written down from current output, and it belongs to the T9.

## Step 5: Stop all writers and unmount

```bash
sudo lsof +D /Volumes/T9 | head

diskutil unmountDisk /dev/diskX
```

The recursive open-file check can take a while on a large volume. `unmountDisk` unmounts every volume on the physical disk. If it reports "Resource busy", close whatever is still using `/Volumes/T9` and retry, and `lsof | grep /Volumes/T9` is the quick way to find it. If you only want to pause here, `diskutil mountDisk /dev/diskX` remounts the drive.

Check: the disk unmounts cleanly, with no process still holding files open.

## Step 6: Erase the whole disk to APFS

This is the destructive step. Replace `diskX` with the identifier you confirmed in Step 4 and read the command once more before pressing Enter.

```bash
diskutil eraseDisk APFS "T9" GPT /dev/diskX
```

If `diskutil` reports a permissions error, rerun with `sudo`. Keeping the volume name `T9` preserves `/Volumes/T9`, which matters because Xcode debug info, build scripts, and project references can embed that absolute path. The default `APFS` format is case-insensitive and case-preserving, which is the safe choice for Xcode. `APFSX`, the case-sensitive variant, is only for a project that truly requires it, since many macOS tools misbehave on case-sensitive volumes. APFS Encrypted is the option if you want the volume encrypted, with the passphrase kept somewhere safe because it cannot be recovered. If Windows access is still needed, that means a separate exFAT partition, since Windows cannot read APFS natively. A second partition was not part of my single-volume setup.

Check: the command completes and the new volume mounts at `/Volumes/T9`.

## Step 7: Verify the new APFS volume

```bash
diskutil list external
diskutil info /Volumes/T9 | grep -E 'File System Personality|Protocol|Disk Size|Volume Free Space|Read-Only'
df -h /Volumes/T9

touch /Volumes/T9/.write-test && rm /Volumes/T9/.write-test && echo "write OK"
```

`File System Personality` should now read `APFS`, the volume should sit in an APFS container, which `diskutil apfs list` shows, and the write test should print `write OK`. A 4 TB drive reports roughly 4.0 TB raw, and `df -h` shows it as `3.6Ti`. That is decimal terabytes against binary tebibytes, 4,000,000,000,000 bytes divided by 1024 to the fourth power, about 3.638 TiB, minus the small EFI partition and rounding. The old exFAT layout reported `3.6Ti` too, so no capacity went anywhere. `df -H /Volumes/T9` shows decimal units if you want to see it the other way.

Check: APFS personality, expected capacity, mounted at `/Volumes/T9`, writable.

## Step 8: Restore the files

```bash
rsync -av --progress /Volumes/Backup/ssd-backup/ /Volumes/T9/
```

Trailing slashes again: this copies the contents of the backup into the root of the new volume. It is resumable the same way as the backup, and it takes roughly the same time. The backup stays untouched until validation at the end.

Check: `rsync` exits with status 0 and the top level of `/Volumes/T9` looks like it did before.

## Step 9: Fix permissions and metadata

The exFAT volume never stored POSIX ownership, permissions, ACLs, symlinks, hard links, or native xattrs, so none of that can be recovered from the backup. What you can do is set sane values on the new volume and clear out the exFAT litter.

```bash
sudo chown -R "$(id -u):$(id -g)" /Volumes/T9
chmod -R u+rwX /Volumes/T9

find /Volumes/T9 -name '._*' -type f -delete
find /Volumes/T9 -name '.DS_Store' -type f -delete
```

The `chown` is only needed if ownership is actually wrong, which is usually not the case on a single-user external volume. The `chmod` gives you read and write on everything and execute on directories and already-executable files. Skip or adjust the `._*` deletion if you have legitimate files whose names start with `._`. Finder tags, quarantine flags, and custom icons were never stored by exFAT as real xattrs, and metadata held in the sidecars is not reattached by `rsync`, so reapply anything you need.

Then restore executable bits and git state where they matter:

```bash
chmod +x /Volumes/T9/path/to/script.sh

cd /Volumes/T9/path/to/repo
git config core.filemode true
git status
git diff --summary
```

On exFAT, repos often needed `core.filemode false` because executable bits could not be stored. On APFS it goes back to `true`, and `git diff --summary` shows the mode changes to review. New symlinks, hard links, executable bits, and xattrs work properly on the drive from here on.

Check: scripts that should run are executable, `git status` is clean or explained, and the `._*` stubs are gone.

## Step 10: See what the drive actually does on APFS

After the migration I benchmarked the new volume on the Intel Mac, a Core i5-8279U with 16 GB of RAM on macOS 15.8.5, the 4 TB T9 on a USB 3.1 Gen 2 link negotiated at 10 Gb/s, encryption off, about 3.3 TiB free. This is an APFS baseline only. I recorded no pre-migration benchmark, so there is no exFAT comparison to make.

Sequential reads peaked at 824 MB/s and sequential writes at 885 MB/s with 8 MB blocks. A 2 GiB copy from the internal disk to the T9 ran at about 902 MB/s, and back at about 767 MB/s. Random 4K reads were the weak spot, about 3,700 IOPS at queue depth 1 and about 25,200 IOPS at queue depth 8, with random writes around 20,000 to 23,000 IOPS. A clean Xcode build with the project and a fresh DerivedData on the T9 took 18.87 seconds, against 19.16 seconds with DerivedData internal and warm caches, and an incremental no-op rebuild took 3.21 seconds.

The Mac's USB link is the bottleneck, at roughly 820 to 900 MB/s practical throughput, so the T9's 20 Gb/s capability sits unused here. Sequential speed is plenty for footage and archives. Small random I/O is where it falls down, which is why DerivedData, caches, simulator devices, and render scratch stay on the internal NVMe. Source on the T9 added no measurable build cost.

Check: your own numbers are in that range for a 10 Gb/s link. Much lower sequential numbers point at the cable or the port, not the filesystem.

## Step 11: Validate, then retire the backup

Run the checks that match your uses before deleting anything. `diskutil verifyVolume /Volumes/T9` and `df -h /Volumes/T9` cover the volume itself. For Xcode, open a project from `/Volumes/T9`, resolve packages, build, and run tests. For video, open a library, play media, and export a short test clip, relinking anything missing. For a VM, start it on the T9, take and restore a snapshot, shut it down cleanly, and restart it. Finally, `diskutil eject /Volumes/T9` should succeed without a "disk in use" complaint, and replugging should mount it back at `/Volumes/T9`.

Keep `/Volumes/Backup/ssd-backup` until all of that passes, then delete it to reclaim the space. If something critical fails, rollback is erasing back to exFAT with `diskutil eraseDisk ExFAT "T9" GPT /dev/diskX`, destructive again, and restoring from the backup, knowing exFAT drops permissions, symlinks, and xattrs on the way back.

The Samsung Magician launchers that shipped on the T9 did not come back. Both are Windows routes in practice, and on macOS `diskutil`, Disk Utility, and `smartctl` cover the basics. The launchers stay in my backup.

Check: every workload you moved the drive for actually runs from `/Volumes/T9`, and only then is the backup deleted.

## References

- [External SSD APFS Migration Guide](https://github.com/robertluwang/hands-on-ai/blob/main/macos/external-ssd-apfs-migration-guide.md)

[![Buy Me A Coffee](https://cdn.buymeacoffee.com/buttons/v2/default-yellow.png)](https://buymeacoffee.com/robertluwang)
