---
layout: post
title: "How to Choose a GL.iNet Router: An Engineer's Buying Guide"
date: 2026-12-09
tags: [gl-inet, openwrt, routers, buying-guide, wifi]
description: "Pick the right GL.iNet model by use case: travel, home, wired VPN gateway or cellular. Specs from official pages, plus what matters if you plan to run OpenWrt."
---

GL.iNet sells a lot of models with similar names, and the product pages all say "VPN" and "OpenWrt". This guide sorts the current lineup by what you'll actually use it for, and points out the specs that matter if you're an engineer who plans to SSH in, install packages, or flash upstream OpenWrt.

All specs below come from GL.iNet's official product pages, checked on 2026-12-09. Specs and SKUs change, so confirm on the product page before you buy, and check current price at the retailer. I'm not quoting prices here.

## Start with the use case, not the Wi-Fi number

Ask four questions first:

1. **Does it travel?** USB-C power and small size matter more than peak Wi-Fi rate.
2. **Do you need Wi-Fi at all?** A wired VPN gateway (the Brume line) is simpler and has no radios to configure.
3. **Is the uplink cellular?** Then you're choosing a modem as much as a router. Check bands for your country.
4. **Will you run upstream OpenWrt or just GL.iNet firmware?** If upstream matters, check the OpenWrt Table of Hardware and the release downloads for your exact model *before* buying.

## Travel routers

| Model | CPU (official page) | RAM / Storage | Wi-Fi | Ethernet | Power |
|---|---|---|---|---|---|
| Opal (GL-SFT1200) | SF19A28 dual-core @1GHz | DDR3 128MB / SPI NAND 128MB | Wi-Fi 5: 300Mbps (2.4GHz), 867Mbps (5GHz) | 1 WAN + 2 LAN, gigabit | Type-C 5V/3A |
| Beryl AX (GL-MT3000) | MediaTek MT7981B dual-core @1.3GHz | DDR4 512MB / NAND 256MB | Wi-Fi 6: 574Mbps (2.4GHz), 2402Mbps (5GHz) | 2.5G WAN + 1G LAN | Type-C 5V/3A |
| Slate AX (GL-AXT1800) | Qualcomm IPQ6000 quad-core @1.2GHz | DDR3L 512MB / NAND 128MB | Wi-Fi 6: 600Mbps (2.4GHz), 1200Mbps (5GHz) | 1 WAN + 2 LAN, gigabit; microSD slot | Type-C 5V/4A |
| Slate 7 (GL-BE3600) | Qualcomm quad-core @1.1GHz | DDR4 1GB / NAND 512MB | Wi-Fi 7: 688Mbps (2.4GHz), 2882Mbps (5GHz) | 2.5G WAN + 2.5G LAN | USB-C PD 5V/3A, 9V/3A, 12V/2.5A; touchscreen |
| Slate 7 Pro (GL-BE10000) | MediaTek quad-core @2.0GHz | DDR4 1GB / NAND 512MB | Wi-Fi 7 tri-band: 688Mbps (2.4GHz), 2882Mbps (5GHz), 5764Mbps (6GHz) | 2.5G WAN + 2.5G LAN | USB PD 5V/3A, 9V/3A, 12V/2.5A; 2.8" touchscreen |

How I'd read this table:

- **Opal** is the budget option. 128MB RAM is fine for the stock firmware's features, but tight if you plan to add many packages.
- **Beryl AX** is the sensible default for most travellers: 5V/3A USB-C (runs from many power banks), 512MB RAM, a 2.5G WAN port, and it's supported by upstream OpenWrt (there's a `glinet_gl-mt3000` profile in the 25.12.6 `mediatek/filogic` target).
- **Slate AX** has three gigabit ports and a microSD slot. It's useful if you want local storage or more wired ports on the road. It also has an upstream profile (`glinet_gl-axt1800` in `qualcommax/ipq60xx`).
- **Slate 7** and **Slate 7 Pro** bring Wi-Fi 7, 1GB RAM and dual 2.5G ports. The Pro adds the 6GHz band. Both need a USB-C PD source that can deliver 9V or 12V to reach full performance, so check your charger. I didn't find either in the 25.12.6 upstream profiles I checked, so if upstream OpenWrt matters to you, check the Table of Hardware first.

## Home and lab routers

| Model | CPU | RAM / Storage | Wi-Fi | Ethernet |
|---|---|---|---|---|
| Flint 2 (GL-MT6000) | MediaTek quad-core @2.0GHz | DDR4 1GB / eMMC 8GB | Wi-Fi 6: 1148Mbps (2.4GHz), 4804Mbps (5GHz) | 2.5G WAN, 2.5G WAN/LAN, 4× 1G LAN |
| Flint 3 (GL-BE9300) | Qualcomm quad-core @1.5GHz | DDR4 1GB / eMMC 8GB | Wi-Fi 7 tri-band: 688 / 2882 / 5765Mbps | 2.5G WAN, 2.5G WAN/LAN, 3× 2.5G LAN |

- **Flint 2** is the one I'd look at for a home or lab router you intend to tinker with: 1GB RAM, 8GB eMMC (plenty of room for packages and logs), six Ethernet ports, and an upstream OpenWrt profile (`glinet_gl-mt6000`). It's powered by a 12V/4A DC barrel jack, so it isn't a travel device.
- **Flint 3** if you specifically need Wi-Fi 7 and 6GHz, and want all LAN ports at 2.5G. Same caution as Slate 7: verify upstream OpenWrt status if that matters to you.

## Wired VPN gateways (no Wi-Fi)

| Model | CPU | RAM / Storage | Ethernet | Power |
|---|---|---|---|---|
| Brume 2 (GL-MT2500) | MediaTek MT7981B dual-core @1.3GHz | DDR4 1GB / eMMC 8GB | 2.5G WAN + 1G LAN | Type-C 5V/2A |
| Brume 3 (GL-MT5000) | MediaTek quad-core @2.0GHz | DDR4 1GB / eMMC 8GB | 1 WAN + 2 LAN, all 2.5G-capable | Type-C 5V/3A |

These are small boxes for a WireGuard/OpenVPN server at home, a site-to-site endpoint, or a wired test gateway on the bench. GL.iNet's docs note that models without Wi-Fi support Router and Bridge modes only (no AP, Extender or WDS modes). Brume 2 has upstream OpenWrt profiles (`glinet_gl-mt2500`, plus an `-airoha` variant, so check which hardware revision you have).

## Cellular

**Spitz AX (GL-X3000)** is the Wi-Fi 6 4G/5G gateway: MediaTek dual-core @1.3GHz, DDR4 512MB / eMMC 8GB, two nano-SIM slots, 2.5G WAN + 1G LAN. **Mudi 7 (GL-E5800)** is the battery-powered 5G Wi-Fi 7 hotspot with a touchscreen and an eSIM chip. For both, the important spec is the modem band list, which differs by regional version (Mudi 7 has NA and EU versions with different 5G NR and LTE bands). Match the bands to your carrier before buying. Note that GL.iNet's docs say Mudi 7 currently does not support firmware flashing through U-Boot recovery, which matters if you like to experiment with firmware.

## Specs that matter for tinkerers

- **RAM ≥ 512MB** if you'll run extra packages (AdGuard Home, Tailscale, tcpdump captures, netem). 128MB works for stock features only.
- **eMMC vs NAND.** The 8GB eMMC models have far more room for packages than the 128–512MB NAND models. That changes how much you can install at runtime.
- **2.5G ports** matter if your uplink or NAS is faster than 1G, or you want an `iperf3` bench that isn't capped by the router's port.
- **Power input.** 5V USB-C models run from power banks. PD 9V/12V models need a proper PD charger.
- **Upstream OpenWrt.** GL.iNet's stock firmware is built on OpenWrt and exposes LuCI (System → Advanced Settings → Go To LuCI), so you get a lot without reflashing. But if you need a clean upstream build, check the downloads server for a matching profile first. As of the 25.12.6 release I found upstream profiles for GL-MT2500, GL-MT3000, GL-MT6000, GL-X3000, GL-AXT1800, GL-MT1300 and GL-AR300M among others.
- **Recovery path.** Most GL.iNet models have a U-Boot web recovery (hold reset at power-on, then browse to 192.168.1.1). Read the debrick page for your model before you experiment.

## My short list

- Travel, general use: **Beryl AX (GL-MT3000)**.
- Travel, need wired ports or storage: **Slate AX (GL-AXT1800)**.
- Travel, want Wi-Fi 7: **Slate 7 (GL-BE3600)**, or **Slate 7 Pro (GL-BE10000)** for 6GHz.
- Home/lab tinkering: **Flint 2 (GL-MT6000)**.
- Wired VPN gateway: **Brume 2 (GL-MT2500)** or **Brume 3 (GL-MT5000)**.
- Cellular: **Spitz AX (GL-X3000)**, after checking bands.

## References

- GL.iNet product pages (specs above): https://www.gl-inet.com/products/gl-mt3000/, https://www.gl-inet.com/products/gl-axt1800/, https://www.gl-inet.com/products/gl-be3600/, https://www.gl-inet.com/products/gl-be10000/, https://www.gl-inet.com/products/gl-sft1200/, https://www.gl-inet.com/products/gl-mt6000/, https://www.gl-inet.com/products/gl-be9300/, https://www.gl-inet.com/products/gl-mt2500/, https://www.gl-inet.com/products/gl-mt5000/, https://www.gl-inet.com/products/gl-x3000/, https://www.gl-inet.com/products/gl-e5800/
- GL.iNet docs, Network Mode: https://docs.gl-inet.com/router/en/4/interface_guide/network_mode/
- GL.iNet docs, What is LuCI: https://docs.gl-inet.com/router/en/4/faq/what_is_luci/
- GL.iNet docs, Using U-Boot to unbrick: https://docs.gl-inet.com/router/en/4/faq/debrick/
- OpenWrt Table of Hardware: https://openwrt.org/toh/start
- OpenWrt 25.12.6 targets: https://downloads.openwrt.org/releases/25.12.6/targets/
