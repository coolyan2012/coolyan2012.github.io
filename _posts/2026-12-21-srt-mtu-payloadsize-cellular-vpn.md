---
layout: post
title: "SRT 1316-Byte Payloads Over Cellular and VPN: The MTU Trap and Why Dropping SRTO_MSS Alone Fails"
date: 2026-12-21 10:00:00 +0800
tags: [srt, streaming, cellular, wireguard, mtu, multi-link, networking]
description: "Why SRT's Ethernet-sized 1316-byte default payload silently crosses path MTU over 4G/5G and WireGuard tunnels, two real traps in Haivision/srt issues (#827, #2589), and how to step down cleanly by 188-byte MPEG-TS multiples."
image: /assets/2026-12-21-srt-mtu-payloadsize/cover_4x5.png
---

*Compiled from official Haivision SRT documentation (`live-streaming.md`, `API-socket-options.md`, `configuration-guidelines.md`) and public `Haivision/srt` GitHub issues (`#827`, `#876`, `#2589`), checked on 2026-12-21. This is a schematic and specification breakdown — not a hands-on bench measurement, and PlayYan does not have a physical BELABOX or cellular bonding rig on the bench.*

![Schematic: SRT wire packet size breakdown across Ethernet, max live payload, IPv6 + WireGuard, and 6x188 TS step-down](/assets/2026-12-21-srt-mtu-payloadsize/cover_4x5.png)

## Speed tests pass, latency is tuned — and the SRT stream still stalls

Earlier we looked at [why SRT's 120 ms default latency breaks on high-RTT links](/2026/12/16/srt-latency-rtt-multiplier.html). Even after you fix latency, there is a second Ethernet-era default hiding in almost every SRT sender and receiver: **packet size**.

Most people never touch `SRTO_PAYLOADSIZE` or `SRTO_MSS` because the defaults work fine on a studio LAN or wired fiber uplink. Move that same encoder onto a 4G/5G modem, a bonded cellular pack, or a WireGuard tunnel back to a private receiver, and packets can start disappearing with no obvious error in the encoder UI.

The reason comes down to basic byte math documented directly in the `Haivision/srt` repository.

## Where 1316 bytes comes from (and why it assumes 1500-byte Ethernet)

In Haivision's official [Live Streaming Guidelines](https://github.com/Haivision/srt/blob/master/docs/features/live-streaming.md), the default live payload size is derived from MPEG-TS and standard Ethernet MTU:

- One MPEG-TS packet is **188 bytes**.
- `7 × 188 = 1316 bytes`, which is the largest multiple of 188 that fits inside a standard 1500-byte Ethernet frame (`8 × 188 = 1504 bytes`, which already overflows 1500B before adding any headers).
- On IPv4, the wire headers are **20 bytes (IPv4) + 8 bytes (UDP) + 16 bytes (SRT) = 44 bytes**.
- That leaves a maximum possible SRT live payload of `1500 - 44 = 1456 bytes` (`SRT_LIVE_MAX_PLSIZE`), and a comfortable **1360-byte IP packet** when carrying `7 × 188 = 1316 bytes`.

Per [`docs/API/API-socket-options.md`](https://github.com/Haivision/srt/blob/master/docs/API/API-socket-options.md), SRT also enforces automatic reductions to the maximum allowed `SRTO_PAYLOADSIZE` when extra headers are negotiated:

- **IPv6:** IP header grows from 20B to 40B (+20B), reducing the max live payload from 1456B to **1436B**.
- **AES-GCM (`SRTO_CRYPTOMODE`):** adds a **16-byte** authentication tag.
- **Built-in FEC packet filter (`SRTO_PACKETFILTER`):** requires additional header space (combined with AES-GCM, the documented maximum drops to **1436B on IPv4** and **1416B on IPv6**).

All of those numbers assume the underlying path actually carries **1500-byte** IP packets without fragmenting or dropping them.

## What happens when you add 4G/5G cellular or WireGuard

Cellular networks and VPN tunnels rarely give you a clean 1500-byte path MTU:

- **WireGuard** adds **60 bytes** over IPv4 (20B IPv4 + 8B UDP + 32B WireGuard) or **80 bytes** over IPv6 (40B IPv6 + 8B UDP + 32B WireGuard), which is why WireGuard defaults its interface MTU to **1420 bytes**.
- **LTE / 5G carriers and PPPoE uplinks** commonly present path MTUs of **1420, 1400, 1380, or 1280 bytes** (the IPv6 minimum MTU).

Look at what happens to the total wire packet size under each combination:

| Configuration | Payload | IP+UDP+SRT | Tunnel / Crypto | Total Wire Size | Fits 1420B MTU? |
|---|---:|---:|---:|---:|---|
| Default `7×188` TS (IPv4, Ethernet) | 1316 B | 44 B | 0 B | **1360 B** | Yes (60 B spare) |
| Max SRT live payload (IPv4) | 1456 B | 44 B | 0 B | **1500 B** | **No** (breaks on LTE/VPN) |
| `7×188` TS + WireGuard (IPv4) | 1316 B | 44 B | 60 B | **1420 B** | Zero headroom (breaks with AES-GCM or PPPoE) |
| `7×188` TS + WireGuard (IPv6) | 1316 B | 64 B | 80 B | **1460 B** | **No** (+40 B over 1420B) |
| **Step-down: `6×188` TS + WireGuard (IPv4)** | **1128 B** | **44 B** | **60 B** | **1232 B** | **Yes** (clears even 1280B) |
| **Step-down: `6×188` TS + WireGuard (IPv6)** | **1128 B** | **64 B** | **80 B** | **1272 B** | **Yes** (clears 1280B–1420B) |
| **Tight tunnel: `5×188` TS + WireGuard + AES-GCM (IPv6)** | **940 B** | **64 B** | **96 B** | **1100 B** | **Yes** (180 B spare under 1280B) |

When an SRT UDP datagram exceeds the path MTU, one of two bad things happens:
1. If the Don't Fragment (DF) bit is set and ICMP "Fragmentation Needed" is blocked along the carrier path, packets hit a **PMTUD blackhole** and vanish silently.
2. If the datagram is fragmented into two IP fragments, losing *either* fragment forces SRT to retransmit the entire original SRT packet — amplifying effective loss and eating into your ARQ overhead budget.

## Two real traps documented in `Haivision/srt`

### Trap 1: Works on DSL, silently dies over LTE (`Haivision/srt#827`)

In [GitHub issue #827](https://github.com/Haivision/srt/issues/827), a user tested increasing payload sizes from 1000B upward in 100B increments. Over DSL, every packet arrived normally. Over LTE, once payloads reached the 1500B threshold, packets left the sender and never arrived at the receiver until the connection timed out.

That is the classic cellular MTU failure mode: your handshake succeeds (control packets are small), low-bitrate test traffic may even pass, and the link only collapses once full-size media datagrams hit the carrier's MTU ceiling.

### Trap 2: Lowering `SRTO_MSS` without lowering TS chunking (`Haivision/srt#2589`)

The instinctive fix is to set `SRTO_MSS` to `1300` or `1360` on the SRT socket and call it a day. That creates a second trap documented in [GitHub issue #2589](https://github.com/Haivision/srt/issues/2589):

- In Live (TSBPD) mode, SRT expects one message to fit inside one SRT data packet.
- If you lower `SRTO_MSS` below your actual write size (for example, `SRTO_MSS = 1300` while your muxer still sends `1316`-byte `7×188` writes), SRT splits one message into two packets — or returns an error from `srt_sendmsg2()` when the write exceeds `SRTO_PAYLOADSIZE`.

Note also how `SRTO_MSS` behaves in [`API-socket-options.md`](https://github.com/Haivision/srt/blob/master/docs/API/API-socket-options.md):
- `SRTO_MSS` is the **full IP packet size** (including IP, UDP, and SRT headers), not the payload size.
- It must be set **pre-bind** (before binding/connecting).
- During the handshake, caller and listener exchange MSS values and **the lower value wins**.

## The clean checklist for cellular, bonded, and VPN SRT links

1. **Step down by whole 188-byte MPEG-TS packets.** Don't pick an arbitrary byte number that splits a 188-byte TS packet across datagrams. Move from `7×188 = 1316` down to **`6×188 = 1128 bytes`** (or **`5×188 = 940 bytes`** on double-encapsulated tunnels or strict 1280B paths).
2. **Match three places together:** your MPEG-TS muxer/sender write size (e.g., FFmpeg `pkt_size=1128`), `SRTO_PAYLOADSIZE` (`1128`), and `SRTO_MSS` (e.g., `1240`–`1300`, leaving headroom for IP+UDP+SRT and any AES-GCM tag).
3. **Set both options pre-connect / pre-bind.** Because MSS is negotiated down to the lower peer, setting a conservative `SRTO_MSS` on your receiver or encoder takes effect only if configured before the socket binds/connects.
4. **Budget for encryption and IPv6 explicitly.** Add +20B if the path uses IPv6 and +16B if AES-GCM is enabled.

## Sources

- Haivision SRT — [Live Streaming Guidelines (`docs/features/live-streaming.md`)](https://github.com/Haivision/srt/blob/master/docs/features/live-streaming.md)
- Haivision SRT — [API Socket Options (`docs/API/API-socket-options.md`: `SRTO_PAYLOADSIZE`, `SRTO_MSS`)](https://github.com/Haivision/srt/blob/master/docs/API/API-socket-options.md)
- Haivision SRT — [Configuration Guidelines (`docs/API/configuration-guidelines.md`)](https://github.com/Haivision/srt/blob/master/docs/API/configuration-guidelines.md)
- Haivision/srt [Issue #827](https://github.com/Haivision/srt/issues/827) — payloads above path MTU not arriving over LTE while working over DSL
- Haivision/srt [Issue #2589](https://github.com/Haivision/srt/issues/2589) — `SRTO_MSS = 1300` splitting 1316B messages into two packets in TSBPD mode
- Haivision/srt [Issue #876](https://github.com/Haivision/srt/issues/876) — `SRT_LIVE_DEF_PLSIZE` (1316) vs `SRT_LIVE_MAX_PLSIZE` (1456)

---

### Need a second pair of eyes on an SRT, SRTLA, or multi-link streaming setup?

If you are debugging SRT/SRTLA drops, RK3588 encoding pipelines, 4G/5G bonding, or private receiver deployments, PlayYan offers remote technical consulting (initial scope check is free; all prices below are starting estimates depending on complexity, with no unverified promises):

- **Log & config diagnosis:** from $49
- **Hardware selection + BOM report:** from $49
- **Standard remote setup:** from $99
- **Deep troubleshooting:** from $149
- **Private receiver deployment:** from $199

Contact: **coolyan2012@gmail.com** or DM **@coolyan2012** on X.