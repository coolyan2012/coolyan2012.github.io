---
layout: post
title: "The Linux Wi-Fi Driver Stack for Embedded Engineers: nl80211, cfg80211, mac80211 and Where Things Break"
date: 2026-12-09
tags: [linux, wifi, drivers, kernel, embedded-linux, debugging]
description: "How a Wi-Fi command travels from iw to the radio on Linux, SoftMAC vs FullMAC, firmware and regulatory loading, and the logs and debugfs files to check first."
---

When a Wi-Fi interface misbehaves on an embedded Linux board, the first useful question is *which layer* owns the problem: userspace, the kernel's wireless core, the driver, the firmware on the chip, or the hardware. Knowing how the stack is put together tells you where to look and which logs actually mean something.

## The path of a command

```
hostapd / wpa_supplicant / iw / NetworkManager     (userspace)
            │  nl80211 (netlink)
            ▼
         cfg80211                                   (kernel: config API, regulatory, scan results)
            │
   ┌────────┴─────────┐
   ▼                  ▼
mac80211          FullMAC driver                    (kernel)
   │              (e.g. brcmfmac)
   ▼                  │
SoftMAC driver        │
(ath9k, ath10k,       │
 ath11k, ath12k,      │
 mt76, iwlwifi,       │
 rtw88, rtw89 ...)    │
   │                  │
   ▼                  ▼
chip firmware / hardware
```

- **nl80211** is the netlink interface userspace uses. `iw`, `hostapd` and `wpa_supplicant` all speak it. (Old tools using Wireless Extensions, such as `iwconfig`, are legacy. Use `iw`.)
- **cfg80211** is the kernel's configuration layer for 802.11 devices. It handles the nl80211 requests, keeps the BSS/scan list, and enforces the regulatory database.
- **mac80211** is a shared software MAC implementation. Drivers that use it ("SoftMAC") let the kernel build and parse most 802.11 frames and manage station state, while the chip/firmware does the time-critical parts.
- **FullMAC** drivers skip mac80211. The chip firmware runs the MAC (and often the connection logic), and the driver translates cfg80211 calls into firmware commands.

Why it matters for debugging: with a SoftMAC driver, the kernel source (mac80211 + driver) explains most behavior and you can trace it. With FullMAC, much of the behavior lives in closed firmware, and your visibility stops at the driver's firmware interface.

## Identify what you're actually running

```sh
iw dev                         # interfaces, their phy, type (managed/AP/monitor), channel
iw list                        # per-phy capabilities: bands, HT/VHT/HE/EHT, supported interface modes and combinations
ethtool -i wlan0               # driver name, version, firmware version, bus-info
readlink /sys/class/net/wlan0/device/driver
lsmod | grep -E 'cfg80211|mac80211|ath|mt76|iwl|rtw|brcm'
modinfo <driver> | grep -E 'filename|firmware|parm'
```

`iw list` is underused. The "valid interface combinations" section tells you whether the chip can run, say, an AP and a station at the same time on different channels. A lot of "it doesn't work in repeater mode" problems are just combinations the hardware doesn't support.

## Firmware loading

Most Wi-Fi chips need firmware loaded by the driver at probe or interface-up. The kernel's firmware loader searches, in order (from the kernel's firmware search path documentation):

```
(optional custom path from firmware_class.path=)
/lib/firmware/updates/$(uname -r)/
/lib/firmware/updates/
/lib/firmware/$(uname -r)/
/lib/firmware/
```

Symptoms of firmware trouble show up in the kernel log:

```sh
dmesg | grep -iE 'firmware|direct firmware load|failed to load|fw version'
```

Common causes on custom boards:

- The firmware file is missing from the rootfs, or has the wrong name for that driver version.
- The firmware version doesn't match what the driver expects (driver updated, firmware not, or the other way round).
- Board-specific calibration/board data is missing or wrong. Many chips need per-board RF calibration files in addition to the main firmware. A wrong board file can give a link that "works" but with poor range, which is easy to misdiagnose as an antenna problem.
- The driver is built in (`=y`) and probes before the rootfs that holds `/lib/firmware` is mounted. Either build the driver as a module or include the firmware in the initramfs or kernel image.

## Regulatory

cfg80211 applies a regulatory domain that limits channels, power and DFS behavior. Per the kernel's regulatory documentation, when the regulatory domain is first set up the kernel requests a database file, `regulatory.db` (built from the wireless-regdb project), and uses it to look up rules per country. The older CRDA userspace agent is the legacy path. If `regulatory.db` is missing from your rootfs, expect a warning in `dmesg` and a restrictive default ("world") domain.

```sh
iw reg get        # global and per-phy regulatory domain in effect
iw reg set CN     # request a country (subject to driver/self-managed rules)
```

Some drivers are **self-managed**: the device's firmware or EEPROM dictates the regulatory domain, and `iw reg set` won't override it. `iw reg get` shows per-phy entries in that case. If an expected channel is missing from `iw list` (marked "disabled" or "no IR"), regulatory is the first suspect.

## Where to look when it misbehaves

**Kernel log, with context:**

```sh
dmesg -T | grep -iE 'wlan|phy[0-9]|ieee80211|<driver-name>'
```

Driver crash/restart messages, firmware asserts, and bus timeouts (PCIe/SDIO/USB) appear here.

**debugfs** (if `CONFIG_MAC80211_DEBUGFS` / driver debugfs are enabled):

```sh
mount -t debugfs none /sys/kernel/debug 2>/dev/null
ls /sys/kernel/debug/ieee80211/phy0/
ls /sys/kernel/debug/ieee80211/phy0/netdev:wlan0/stations/
```

mac80211 exposes per-phy and per-station state here. Many drivers add their own files (firmware stats, rate control info, register dumps) under the same phy directory. Exact contents vary by driver and kernel version, so explore, and check the driver source for what each file means.

**Tracepoints:** mac80211 and cfg80211 have tracepoints you can record without rebuilding:

```sh
trace-cmd record -e mac80211 -e cfg80211 sleep 20
trace-cmd report | less
```

This shows the sequence of driver callbacks (for example station state changes, key installs, channel switches) with timestamps. It's the fastest way to see whether the kernel asked the driver to do something and whether the driver answered.

**Userspace debug output:**

```sh
wpa_supplicant -dd -t -i wlan0 -c /etc/wpa_supplicant.conf    # verbose, timestamped
hostapd -dd -t /etc/hostapd.conf
```

## Embedded-specific traps

- **Kernel and driver version skew.** OpenWrt and many BSPs ship wireless drivers through *backports* (newer mac80211/drivers compiled against an older kernel). When reading source to explain a behavior, read the backports version actually built, not mainline.
- **Vendor out-of-tree drivers.** Some SoC vendors ship their own Wi-Fi stacks outside mainline. Tools like `iw` may only partially work, and debugging relies on vendor utilities. Factor this into chip selection if long-term maintainability matters.
- **Power save.** Client power save can add latency and missed broadcasts on some chip/AP combinations. To test, `iw dev wlan0 set power_save off`, then re-test. Treat that as a diagnostic step, not automatically as the fix.
- **Bus problems that look like Wi-Fi problems.** SDIO clock or signal integrity issues, PCIe link retraining, or USB power can cause timeouts the driver reports as firmware failures. Check the bus logs before blaming firmware.
- **Interface combinations.** Check `iw list` before designing a feature around concurrent AP+STA or multiple APs.

## Quick triage checklist

- [ ] `ethtool -i wlan0`: driver and firmware versions recorded
- [ ] `dmesg`: no firmware load errors, crashes, or bus timeouts
- [ ] `iw reg get`: correct country, expected channels enabled in `iw list`
- [ ] `iw list`: required interface combinations supported
- [ ] Power save off as a test
- [ ] Tracepoints / debugfs captured around the failure
- [ ] Source read at the exact driver version (backports or vendor tree)

## References

- Linux wireless documentation: https://wireless.docs.kernel.org/en/latest/
- cfg80211 kernel API: https://docs.kernel.org/driver-api/80211/cfg80211.html
- mac80211 kernel API: https://docs.kernel.org/driver-api/80211/mac80211.html
- Firmware search paths: https://docs.kernel.org/driver-api/firmware/fw_search_path.html
- Linux wireless regulatory (kernel docs): https://docs.kernel.org/networking/regulatory.html
- Regulatory overview (wireless docs): https://wireless.docs.kernel.org/en/latest/en/developers/regulatory.html
- iw: https://wireless.docs.kernel.org/en/latest/en/users/documentation/iw.html
