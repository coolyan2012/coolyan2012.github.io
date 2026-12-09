---
layout: post
title: "Getting Packages onto OpenWrt: apk, opkg, and When to Use the Image Builder"
date: 2026-12-09
tags: [openwrt, linux, embedded-linux, routers, how-to]
description: "How package management works on OpenWrt 25.12 (apk) and 24.10 (opkg), why kmods break across releases, and when to bake packages in with the Image Builder."
---

Most "the package is missing" problems on OpenWrt come down to three things: the package manager changed, the kernel module doesn't match the running kernel, or the overlay partition is full. This post covers all three and shows when it is better to stop installing packages at runtime and build them into the image instead.

## Which package manager does your release use?

OpenWrt switched package managers between release branches:

- **OpenWrt 24.10.x and earlier** use `opkg` and `.ipk` packages.
- **OpenWrt 25.12.x** uses `apk` (apk-tools v3, the same tool family Alpine Linux uses) and `.apk` packages.

You can confirm this yourself: browse `https://downloads.openwrt.org/releases/25.12.6/packages/` and every file is an `.apk`; the 24.10 trees still contain `.ipk` files. If you're following an older tutorial that says `opkg install`, and your router runs 25.12, the command simply won't exist.

Check what you are running before anything else:

```sh
cat /etc/openwrt_release
uname -r
```

On the 25.12.6 x86/64 build, for example, the manifest lists kernel 6.12.112. Your target may differ, so trust `uname -r` on the device, not a blog post.

## Day-to-day commands, side by side

| Task | opkg (24.10) | apk (25.12) |
|---|---|---|
| Refresh package lists | `opkg update` | `apk update` |
| Install | `opkg install tcpdump` | `apk add tcpdump` |
| Remove | `opkg remove tcpdump` | `apk del tcpdump` |
| Search | `opkg find '*tcpdump*'` | `apk search tcpdump` |
| List installed | `opkg list-installed` | `apk list --installed` |
| Files in a package | `opkg files tcpdump` | `apk info -L tcpdump` |
| Install a local file | `opkg install ./foo.ipk` | `apk add --allow-untrusted ./foo.apk` |

A typical session on a 25.12 device:

```sh
apk update
apk search iperf
apk add iperf3 tcpdump ethtool
apk list --installed | grep -E 'iperf3|tcpdump|ethtool'
```

The package lists live in RAM on most devices, so after every reboot you need `apk update` (or `opkg update`) again before installing.

`--allow-untrusted` skips signature checks. Use it only for packages you built yourself or got from a source you trust, and never on a router you don't control.

## Don't bulk-upgrade packages

It's tempting to run the equivalent of "upgrade everything". OpenWrt's documentation has warned against this for years. Base packages and the kernel are tied to the firmware image, and partial upgrades can leave libraries and binaries out of step, or fill the overlay halfway through. The supported way to move to a newer release is a full firmware upgrade (sysupgrade), not upgrading packages one by one.

For upgrades that keep your installed package set, OpenWrt provides Attended Sysupgrade: the `owut` command-line tool (it's in the default 25.12.6 x86/64 image) or the `luci-app-attendedsysupgrade` web UI. They request a new image built with your current package list from the upstream build server, then flash it.

## Why kernel modules fail to install

Kernel modules (`kmod-*`) are built against one exact kernel build. On the download server they live under a directory named after the kernel version plus a hash, for example:

```
targets/x86/64/kmods/6.12.112-1-b4125196ecec75391093e1e2edeba490/
```

That hash matters. A `kmod-netem` from a snapshot or from a different point release will refuse to install, or install and fail to load, on your release build. Rules of thumb:

- Install kmods only from the feed that matches your exact release and target. The default feed configuration on a release image already points there.
- If you are on a **snapshot**, kmods disappear from the server as soon as a newer kernel build is published. Install everything you need right after flashing, or build an image that already contains them.
- Vendor firmware (GL.iNet, for example) uses its own kernel builds and feeds. Use the vendor's package feed, not upstream kmods.

Check whether a module is loaded and what it depends on:

```sh
lsmod | grep sch_netem
modinfo sch_netem 2>/dev/null || ls /lib/modules/$(uname -r)/ | grep netem
dmesg | tail -n 20
```

## Overlay space: the silent failure

On a typical squashfs install, the read-only root is combined with a small writable overlay. Every package you add at runtime goes into that overlay.

```sh
df -h /overlay
```

If you're near the limit, an install can fail halfway and leave a broken package state. Small-flash devices (16 MB NOR and below) hit this quickly. A package that is built into the squashfs image is compressed with the rest of the root filesystem, so it typically takes less flash than the same package installed into the overlay.

## When to switch to the Image Builder

Runtime installs are fine for a quick test. Use the Image Builder when:

- you need the same package set on more than one device,
- you depend on kmods and want them to survive kernel churn,
- flash is tight,
- you want your config (`/etc/config/*`, scripts, keys) baked into the first boot.

The Image Builder is a prebuilt toolchain plus package repository for one target. It doesn't compile anything; it assembles an image from existing packages, so it runs in minutes on an ordinary Linux PC. For 25.12.6 x86/64 the archive is `openwrt-imagebuilder-25.12.6-x86-64.Linux-x86_64.tar.zst` in the target directory on downloads.openwrt.org; each target has its own.

```sh
tar --zstd -xf openwrt-imagebuilder-25.12.6-<target>-<subtarget>.Linux-x86_64.tar.zst
cd openwrt-imagebuilder-25.12.6-*/
make info            # lists available device profiles
```

Then build for one profile. The example below uses the GL.iNet GL-MT3000 profile, which lives in the `mediatek/filogic` Image Builder, not the x86 one. Add and remove packages (a leading `-` removes a default package) and drop in your own files:

```sh
mkdir -p files/etc/config
cp ~/my-configs/network files/etc/config/network

make image \
  PROFILE="glinet_gl-mt3000" \
  PACKAGES="iperf3 tcpdump ethtool tc-full kmod-netem kmod-ifb kmod-sched-core -ppp -ppp-mod-pppoe" \
  FILES="files"
```

The output lands in `bin/targets/<target>/<subtarget>/`. Pick the `sysupgrade` image for an already-running OpenWrt device and the `factory` image for a first install from stock firmware, as the device's wiki page specifies.

If you'd rather not set up the Image Builder locally, the web Firmware Selector (firmware-selector.openwrt.org) lets you add packages to a release image in a browser and uses the same build infrastructure.

Be careful with `FILES`: anything you put there overrides the defaults on first boot. A wrong `network` file can lock you out of a device with no serial console. Test on a device you can recover first.

## Image Builder vs SDK vs full build

- **Image Builder**: assemble images from existing packages. Covers most needs.
- **SDK**: compile an extra package (your own daemon, or something not in the feeds) against the release's toolchain, producing a package that installs on that release.
- **Full buildroot**: needed when you change kernel config, patch drivers, or add a device. Slowest, most control.

Pick the lightest tool that does the job. Use the Image Builder when you only need to choose packages, and move to the SDK when you have code to compile.

## Quick checklist

- [ ] `cat /etc/openwrt_release`: is this 24.10 (opkg) or 25.12 (apk)?
- [ ] `apk update` / `opkg update` after every reboot before installing
- [ ] kmods from the matching release feed only
- [ ] `df -h /overlay` before installing anything large
- [ ] No bulk package upgrades; use sysupgrade or Attended Sysupgrade
- [ ] Repeated setups → Image Builder with `PACKAGES` and `FILES`

## References

- OpenWrt downloads (release trees, Image Builder, SDK): https://downloads.openwrt.org/releases/
- OpenWrt opkg guide: https://openwrt.org/docs/guide-user/additional-software/opkg
- OpenWrt Image Builder guide: https://openwrt.org/docs/guide-user/additional-software/imagebuilder
- OpenWrt Firmware Selector: https://firmware-selector.openwrt.org/
- apk-tools documentation: https://gitlab.alpinelinux.org/alpine/apk-tools/-/tree/master/doc
