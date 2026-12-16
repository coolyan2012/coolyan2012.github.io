---
layout: post
title: "SRT latency is math, not a guess: the RTT multiplier rule"
date: 2026-12-16 12:00:00 +0800
tags: [srt, streaming, irl-streaming, srtla, networking]
description: "Why SRT's 120 ms default is a LAN number, how Haivision's RTT × multiplier table works, and how to size latency and overhead for real links. Compiled from public docs."
image: /assets/srt-latency-rtt-multiplier/cover_4x5.png
---

![SRT latency = RTT × multiplier, schematic](/assets/srt-latency-rtt-multiplier/cover_4x5.png)

*Schematic. Compiled from public sources (Haivision SRT Deployment Guide, libsrt docs). No hardware was tested for this post.*

"Raise your SRT latency" is the most common advice in streaming forums. It's usually right, but it's rarely specific. Raise it to what? And on which end?

The SRT docs answer both questions. Here is what they say.

## The default is 120 ms, and that's a LAN number

In libsrt, `SRTO_LATENCY` defaults to **120 ms** in live mode. That one option sets two values: the receive latency (how long the receiver buffers before handing packets to the decoder) and the peer latency (what it asks the other side to use).

120 ms is fine on a local network or a clean wired link. It's not a value anyone tuned for a phone on 4G in a crowd.

## The formula: latency = RTT × multiplier

Haivision's SRT Deployment Guide puts it in one line:

```
SRT Latency = RTT Multiplier × RTT
```

Why RTT? SRT recovers lost packets by retransmitting them. Each retry costs at least one round trip: the receiver notices a gap, sends a NAK, and the sender resends. The latency buffer is the time budget for all of that to happen before the packet's playout deadline.

The guide describes the multiplier as roughly the number of times SRT can try to resend a packet before giving up. On a "fairly good network" (0.1–0.2% loss, no burst loss), its rule of thumb is about **4× RTT**.

So 120 ms covers only about 30–40 ms of RTT at a 3–4× multiplier. Anything slower, and the default leaves no room for a second try.

## The table

The guide includes a table built from a constant-loss model:

| Packet loss | ≤1% | ≤3% | ≤7% | ≤10% | ≤12% | ≤21% | ≤25% | ≤27% | ≤30% | ≤40% |
|---|---|---|---|---|---|---|---|---|---|---|
| Min RTT multiplier | 3 | 4 | 6 | 8 | 8 | 10 | 13 | 14 | 14 | 30 |
| Bandwidth overhead | 1% | 4% | 9% | 15% | 20% | 38% | 46% | 50% | 61% | 97% |
| Min latency (RTT ≤ 20 ms) | 60 | 80 | 120 | 160 | 160 | 200 | 260 | 280 | 280 | 600 |

Two caveats come straight from the docs. The numbers are "conservative guidance". And they're based on a model that used an earlier SRT version, so newer versions and better devices may do better.

## A worked example

This is arithmetic, not a measurement:

- You measure an RTT of 80 ms from your encoder to your receiver.
- Your link loses up to about 3% of packets.
- The table says a multiplier of 4, so latency = 80 × 4 = **320 ms**.
- It also says you need about 4% bandwidth overhead for retransmissions.

If loss climbs to around 10%, the multiplier becomes 8. The same 80 ms RTT now needs **640 ms**, plus about 15% overhead.

Notice the pattern: loss pushes the multiplier up, and RTT scales it. A link with high RTT and moderate loss can need far more than you'd guess.

## Both ends set it, and the higher one wins

This trips people up. The libsrt docs say the latency actually used on a connection is negotiated during the handshake. It's the **maximum** of the receiver's `SRTO_RCVLATENCY` and the sender's `SRTO_PEERLATENCY`.

In practice:

- If you raise latency on the encoder but the receiver asks for more, the receiver's value is used.
- If you lower it on one side to "reduce delay" and nothing changes, the other side is probably asking for more.
- When you troubleshoot, check both configs and read the negotiated value from your tool's stats, not just what you typed.

## Burst loss is a different problem

Constant loss and burst loss need different fixes, and the guide is clear on this.

With **constant loss** (say 5% spread over time), more latency helps. It gives retransmitted packets more chances to arrive.

With **burst loss** (nothing arrives for 100 ms, then the link comes back), the problem is bandwidth. The sender must resend that whole block *on top of* the live stream, inside the latency window. At low latency, it may need to briefly double its send rate.

So at low latency, you need *more* bandwidth headroom. In libsrt that's `SRTO_OHEADBW`, the recovery overhead above the input rate. Its default is 25%, and the docs warn against setting it too low. If your uplink is already near its limit at your video bitrate, there is no room for recovery, whatever latency you pick.

## What "too low" looks like

In live mode, too-late packet drop (`SRTO_TLPKTDROP`) is on by default. Packets that miss their playout time are skipped, and the receiver moves on.

That means a latency that's too low usually doesn't show up as growing delay. It shows up as glitches: macroblocks, frozen frames, audio pops, or "dropped packets" counters climbing in your stats. If you see those on a link that otherwise has plenty of bandwidth, latency is the first knob to check.

## A practical order of operations

1. **Measure RTT** between your encoder and receiver, ideally under load and over the network you'll actually use.
2. **Estimate loss.** Most SRT tools show loss and retransmit counts.
3. **Pick the multiplier** from the table and compute latency. Round up.
4. **Set it on both ends**, then confirm the negotiated value.
5. **Leave bandwidth headroom**: your bitrate plus overhead must fit the uplink, with extra for bursts.
6. **Recheck when the network changes.** A venue, a moving vehicle, or a different carrier can change RTT and loss a lot.

## Where bonding fits

Bonding tools like SRTLA spread SRT packets across several links. They don't remove the latency budget. Retransmissions still have to land inside the window. I wrote up how SRTLA schedules packets in an [earlier post on BELABOX and RK3588](/2026/12/10/belabox-rk3588-diy-pitfalls.html).

One open question I don't have a sourced answer for: when links have very different RTTs, should you size latency from the worst link or the average? If you've run this in the field, I'd like to hear what worked.

## Need a second pair of eyes?

If your SRT or SRTLA setup drops out and you want someone to look at logs and configs, I offer remote help: log and config diagnosis from $49, remote setup from $99. No promises on results before I've seen your setup. Email coolyan2012@gmail.com or DM [@coolyan2012](https://x.com/coolyan2012).

## Sources

- Haivision SRT Deployment Guide, RTT Multiplier: https://doc.haivision.com/SRT/1.5.7/rtt-multiplier
- Haivision SRT Deployment Guide, Latency: https://doc.haivision.com/SRT/1.5.7/latency
- libsrt socket options (SRTO_LATENCY, SRTO_RCVLATENCY, SRTO_OHEADBW, SRTO_TLPKTDROP): https://github.com/Haivision/srt/blob/master/docs/API/API-socket-options.md
