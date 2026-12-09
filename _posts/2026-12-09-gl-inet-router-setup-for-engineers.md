---
layout: post
title: "Setting Up a GL.iNet Router the Engineer's Way: First Boot to SSH, LuCI and a Clean Test Network"
date: 2026-12-09
tags: [gl-inet, openwrt, routers, how-to, networking]
description: "A practical GL.iNet setup checklist: first boot, firmware updates, SSH and LuCI, repeater mode, subnet conflicts, packages, and recovery if things go wrong."
---

GL.iNet routers ship with a friendly web panel on top of OpenWrt. That combination makes them useful on a bench as well as in a backpack: you get a sane UI for daily use and a real Linux system underneath. This is the setup sequence I'd follow on a new unit, written for people who will eventually SSH in. Everything here follows GL.iNet's official v4 docs, linked at the end.

## 1. First boot

Per GL.iNet's first-time setup guide:

1. Power the router. Models with a microSD/TF slot need the card inserted *before* power-on; hot-swapping isn't supported.
2. Connect a laptop by Ethernet to a LAN port, or join the default Wi-Fi. The SSID and key are on the bottom label, and the QR code there encodes them. (Some older models use `goodlife` as the default key.)
3. Browse to `http://192.168.8.1`, set the admin password, then set the Wi-Fi name and key.
4. Choose an internet source: Ethernet WAN, Repeater (existing Wi-Fi), USB tethering, or a USB/cellular modem.

Use a long, unique admin password. It's also the root password for SSH and LuCI.

## 2. Update firmware before anything else

Go to **SYSTEM → Upgrade**.

- **Online Upgrade** pulls the latest official firmware. If it reports *Download Failed*, GL.iNet's docs say to check **System → Time Zone** and sync to the browser; a wrong clock breaks TLS downloads.
- **Local Upgrade** takes a file from the download center (dl.gl-inet.com). Use it to pin a specific version or test a beta.
- **Keep Settings** keeps your config and prompts you to reinstall user packages after the upgrade. The docs say *not* to keep settings when downgrading.
- Don't cut power during an upgrade.

Leave the "Accept Preview Plan" option off on anything you depend on. Preview builds are, as the docs put it, possibly not stable.

## 3. SSH

SSH is enabled by default on port 22 (**SECURITY → Admin Access**, firmware v4.9 and later). Log in as root with the admin password:

```sh
ssh root@192.168.8.1
```

First things I check on any OpenWrt-based box:

```sh
cat /etc/openwrt_release      # base OpenWrt version used by this firmware
uname -a
df -h /overlay                # free space for packages
free -m
ip -br addr
logread | tail -n 50
```

If you'll leave the router on untrusted networks, disable password SSH and use keys. Put your public key in `/etc/dropbear/authorized_keys` (OpenWrt's default SSH server is Dropbear), confirm key login works, then turn off password authentication.

## 4. LuCI, when you need the raw OpenWrt settings

The GL.iNet panel covers common tasks. For anything else, use LuCI, OpenWrt's own web UI: **SYSTEM → Advanced Settings → Go To LuCI**. The login is the same admin password. GL.iNet's Admin Access page notes LuCI may need to be installed from Advanced Settings first, and by default listens on HTTP 8080 / HTTPS 8443.

A word of caution: the GL.iNet UI and LuCI write to the same UCI config files. If you change something in LuCI that the GL.iNet panel also manages (Wi-Fi, WAN, firewall zones), the panel may overwrite it later, or show stale state. Keep LuCI for things the panel doesn't expose, and note what you changed.

## 5. Repeater mode on hotel and lab Wi-Fi

**INTERNET → Repeater → Connect** joins an existing Wi-Fi network. By default this is WISP mode: the router makes its own subnet and firewalls you from the upstream network. That's what you want on public Wi-Fi.

Options worth knowing (from the Repeater doc):

- **Lock BSSID**: stick to one specific AP when several share the SSID. That's useful when debugging roaming or a flaky AP, because otherwise the router may hop between APs.
- **Manually Set Static IP**: for lab networks without DHCP.
- **MTU**: default 1500. Lower it if you're behind a tunnel and seeing stalled large transfers.
- **Captive portals**: "Auto-Enable Login Mode for Public Hotspots" suspends some services and switches DNS to automatic so the portal page can load. The docs warn this can expose DNS activity to the hotspot operator.
- **MAC Mode**: Factory, Clone, or Random. This is handy when a hotspot ties a login to a device MAC.

Remember the router only sees networks on channels it supports. If an AP is on a channel your region setting doesn't allow, it won't appear in the scan.

## 6. Subnet conflicts

GL.iNet's default LAN is `192.168.8.0/24`. If the upstream network uses the same range, the panel shows "LAN subnet is in conflict with the WAN subnet". Fix it under **NETWORK → LAN** by changing the third octet, for example to `192.168.10.1`, then reconnect to the new address.

On a test bench I'd change it up front anyway. A distinct subnet per test router makes packet captures and logs much easier to read.

## 7. Pick the right network mode

**NETWORK → Network Mode** offers Router, Access Point, Extender and WDS on Wi-Fi models (some models lack WDS). Wired-only models (Brume 2, Brume 3) offer Router and Bridge.

The one that bites people: in **Access Point, WDS or Bridge** mode, the router no longer answers on `192.168.8.1`. Find its new address in the upstream router's DHCP leases. If you can't, holding reset for about 4 seconds returns it to Router mode, per the docs. Also, in any non-Router mode, features like VPN, AdGuard Home, Tailscale, DHCP server and port forwarding are disabled.

## 8. Packages and plug-ins

**APPLICATIONS → Plug-ins** is a front end to the package manager. Two rules from GL.iNet's docs:

- Click **Update** before installing third-party plug-ins.
- **Don't update the pre-installed plug-ins** that ship with the firmware (nginx, AdGuard Home, Tailscale and similar). The firmware expects its own versions.

From SSH you can use the package manager directly. Check `/etc/openwrt_release` first: GL.iNet firmware tracks its own OpenWrt base version, so use whatever tool that base provides (`opkg` on 24.10-based builds and earlier, `apk` on 25.12-based ones), and install from GL.iNet's feeds. Upstream kmods won't match a vendor kernel.

## 9. Acceleration vs. measurement

Newer firmware has **Network Acceleration** (older firmware: Hardware Acceleration). GL.iNet's own doc says that with hardware acceleration on, features that rely on the Linux networking stack or qdiscs, such as client speed statistics and per-client speed limits, don't work properly. If you're running `tc`/netem experiments or SQM, turn acceleration off while testing.

## 10. Know your recovery path before you need it

Read the U-Boot debrick page for your exact model now, not when the router is bricked. The general procedure: download the firmware, set your PC to a static address such as `192.168.1.2`, hold reset while powering on, release at the model-specific LED or screen cue, then upload firmware at `http://192.168.1.1`. U-Boot recovery wipes settings and plug-ins. GL.iNet notes some models (currently the GL-E5800 Mudi 7) don't support U-Boot flashing.

A factory reset without reflashing is under **SYSTEM → Reset Firmware** ("Delete All and Reboot"), or via the reset button. It wipes all settings, applications and data.

## Setup checklist

- [ ] Admin password set; strong and unique
- [ ] Firmware updated (no preview builds on critical units)
- [ ] LAN subnet changed if it may collide upstream
- [ ] SSH keys installed; password SSH off if exposed
- [ ] `cat /etc/openwrt_release` noted for package work
- [ ] Network mode chosen; know how to find the router in AP/Bridge mode
- [ ] Acceleration off when doing traffic shaping or measurements
- [ ] Debrick procedure for this model read and bookmarked

## References

- First time setup: https://docs.gl-inet.com/router/en/4/faq/first_time_setup/
- Upgrade: https://docs.gl-inet.com/router/en/4/interface_guide/upgrade/
- Admin Access (SSH, LuCI ports): https://docs.gl-inet.com/router/en/4/interface_guide/admin_access/
- SSH log in to the router: https://docs.gl-inet.com/router/en/4/tutorials/ssh_log_in_to_the_router/
- What is LuCI: https://docs.gl-inet.com/router/en/4/faq/what_is_luci/
- Repeater: https://docs.gl-inet.com/router/en/4/interface_guide/internet_repeater/
- Subnet conflict: https://docs.gl-inet.com/router/en/4/faq/how_to_resolve_a_subnet_conflict/
- Network Mode: https://docs.gl-inet.com/router/en/4/interface_guide/network_mode/
- Plug-ins: https://docs.gl-inet.com/router/en/4/interface_guide/plugins/
- Hardware Acceleration: https://docs.gl-inet.com/router/en/4/interface_guide/hardware_acceleration/
- U-Boot debrick: https://docs.gl-inet.com/router/en/4/faq/debrick/
- OpenWrt Dropbear key authentication: https://openwrt.org/docs/guide-user/security/dropbear.public-key.auth
