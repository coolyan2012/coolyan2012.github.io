---
layout: post
title: "Why Adding a Weak 3rd Cellular Modem Can Wreck an SRTLA Bond (and How PR #43 Fixes It)"
date: 2026-12-25 10:00:00 +0800
tags: [srtla, srt, multi-link, cellular, bonding, irl-streaming, rk3588]
description: "A walkthrough of irlserver/srtla_send issue #38 and PR #43 (merged Dec 23, 2026): how a slow 80 kbit/s backup link pulled 2.57–3.43 Mbit/s of overflow, pushed SRT retransmits to 51–61%, and how delivery-based ACK caps fixed it in lab simulations."
image: /assets/2026-12-25-srtla-slow-link-overflow/cover_4x5.png
---

*Compiled from public GitHub sources — [irlserver/srtla_send issue #38](https://github.com/irlserver/srtla_send/issues/38), [PR #43](https://github.com/irlserver/srtla_send/pull/43), [PR #40](https://github.com/irlserver/srtla_send/pull/40), [PR #41](https://github.com/irlserver/srtla_send/pull/41), and [issue #25](https://github.com/irlserver/srtla_send/issues/25) — checked on 2026-12-25. Every number below comes from the reporter's and maintainer's lab shapers/simulators. PlayYan does not have a physical BELABOX or cellular bonding rig on the bench, and none of these results have been verified on real cellular modems yet.*

![Schematic comparing SRTLA enhanced mode before and after PR #43 when pairing two LTE-like links with one EDGE-like link](/assets/2026-12-25-srtla-slow-link-overflow/cover_4x5.png)

Most field engineers assume a third modem is free insurance. Even if one carrier drops to a crawl in a forest or crowded venue, having it plugged into a bonding pack should at worst contribute a trickle of packets and at best keep the SRT session alive if the better links die.

A bug report filed in `irlserver/srtla_send` on December 19, 2026 — and fixed in PR #43 four days later — shows why that assumption breaks down when a bonding scheduler isn't careful about **heterogeneous links**.

This builds on two earlier protocol checks we wrote up: [SRT's 120 ms default latency vs. RTT](/2026/12/16/srt-latency-rtt-multiplier.html) and [the 1316-byte payload MTU trap over cellular and WireGuard](/2026/12/21/srt-mtu-payloadsize-cellular-vpn.html). Even when latency and MTU are dialed in, the *uplink scheduler* can still shoot your stream in the foot.

## The Scenario: Two LTE-Like Links + One EDGE-Like Fallback

In [issue #38](https://github.com/irlserver/srtla_send/issues/38), reporter `thejoeejoee` (targeting live H.265 from a Radxa ROCK 5B+ RK3588 backpack for orienteering races in forests) reproduced a failure using a user-space UDP shaper between sender uplink IPs and a `mediamtx` SRTLA receiver:

- **Links `a` and `b` (LTE-like):** `1.5 Mbit/s` each, `30 ± 5 ms` delay
- **Link `c` (EDGE-like):** `80 kbit/s`, `600 ± 300 ms` delay, `2%` loss, `30 kB` tail-drop queue (~3 s at 80 kbit/s)
- **Encoder / SRT setup:** H.265 720p25 from GStreamer `srtsink`, ABR driving near capacity, SRT latency `2000 ms`, `srtla_send` enhanced mode defaults

The expectation is straightforward: while `a` and `b` are healthy, `c` should carry almost no video payload. Every video packet dropped into a 3-second `80 kbit/s` queue turns into a sequence-number hole that forces the receiver to wait or NAK.

Yet when `a` and `b` ran near capacity, adding `c` made the bond dramatically worse — not better.

## Two Bugs Stacked Together

In `srtla_send` prior to PR #43, a late link was only excluded while at least one healthy link stayed *under* its in-flight cap (`any_unconstrained && late`). When both `a` and `b` were full (~80% of ticks in the initial report), `any_unconstrained` flipped to `false`, and `c` began catching overflow on raw score.

On the original `v4.2.0` (`c806aed`) report, link `c` averaged `~0.60 Mbit/s` sent against `0.08 Mbit/s` of capacity, and produced a 2.1 s receiver freeze in one of four 90 s runs (longest gap `0.57–2.12 s` vs. `0.18–0.64 s` on `a + b` alone).

When maintainer `datagutt` dug into the scheduler, two deeper causes came out ([PR #43](https://github.com/irlserver/srtla_send/pull/43)):

1. **The in-flight cap followed the *sent* rate, not the delivered rate.** Starting from an assumed `1 Mbit/s`, overloading a slow link actually pushed up the cap that was supposed to restrain it.
2. **The in-flight count missed the queue.** When a resend for a stuck packet arrived over `a` or `b`, that packet was removed from `c`'s count too. Link `c` then *looked* empty and got fed even more traffic.

### Why a Naive "Always Hold Out Late Links" Patch Backfired

Before PR #43, the reporter tested a one-line workaround: holding `c` out whenever *any* healthy link existed (`any_quality_ok && late`), capped or not. It made throughput *worse* (`1.58–2.02 Mbit/s` delivered across 3 runs vs. `2.09–2.21 Mbit/s` unpatched) by creating a ~20-second sawtooth:

1. `c` is held out (`15–60 kbit/s`).
2. Its queue drains and RTT drops, so after 10–15 s the classifier marks it `healthy`.
3. `c` re-enters with `inflight=0` and a huge stale window, grabbing **10–24 Mbit/s** for ~2 s.
4. Most of that burst drops, RTT explodes past 2.9 s, and `c` gets kicked out again.

Without capping a link to what it can actually deliver, exclusion rules just turn steady overflow into periodic explosions.

## What PR #43 Changed (Merged Dec 23, 2026)

PR #43 (`19e470dda83b505480670a468959a37991ad8779`, sitting on top of the handshake refactor in [PR #40](https://github.com/irlserver/srtla_send/pull/40) and resend routing fix in [PR #41](https://github.com/irlserver/srtla_send/pull/41)) changed the core feedback loop:

- **Delivery-based cap:** Each link may have at most **1.5 round trips** of what its *own* SRTLA ACKs confirm as delivered, with a minimum floor of **16 packets**.
- **Per-link on-path accounting:** That cap is compared against packets that the link's own feedback has not yet confirmed as arrived or lost (`connection/delivery.rs`). Resends finishing on `a` or `b` no longer make `c` look empty.
- **Controlled rejoin:** The 16-packet floor caps the burst when a held-out link returns, avoiding the need to manually flag links as standby.
- **Enhanced-mode weights:** Link weights now work in enhanced mode as a preference (full links still overflow to others).
- **Bonus stall-guard fix:** A separate bug where keepalives could keep resetting a held-out link's return timer was also fixed.

## Lab Results: Before vs. After PR #43

In the same December 23 lab comparison (`4 × 90 s` runs per case, `main` at `19e470d` vs. `a6a4322` — note the reporter updated their ABR between Dec 19 and Dec 23, so compare columns within this Dec 23 table rather than against the Dec 19 run):

| Metric (4 × 90 s lab runs) | `a + b` (`a6a4322`) | `a + b` (`19e470d`) | `a + b + c` (`a6a4322`) | `a + b + c` (`19e470d`) |
| --- | --- | --- | --- | --- |
| Freezes > 2 s | 0, 0, 0, 0 | 0, 0, 0, 0 | 0, 0, 0, 0 | 0, 0, 0, 0 |
| Longest video packet gap | 0.27–0.71 s | 0.38–0.58 s | 0.61–1.52 s | **0.19–0.88 s** |
| Total delivered | 2.22–2.49 Mbit/s | 2.49–2.64 Mbit/s | 1.95–2.63 Mbit/s | 2.19–2.57 Mbit/s |
| SRT retransmitted | 8.0–11.9% | 0.0–8.6% | **51.2–61.1%** | **6.1–15.6%** |
| Sent to link `c` (sender side) | — | — | **2.57–3.43 Mbit/s** | **0.10–0.14 Mbit/s** |

And the re-admission spike on link `c` vanished: peak rate within 3 s of rejoin dropped from **6–8 Mbit/s** (`a6a4322`) to **0.1–0.2 Mbit/s** (`19e470d`).

In maintainer `datagutt`'s own 60 s repository simulator (#41 vs. PR #43), packets sent to an EDGE-like link with 480-packet capacity dropped from **4,440 → 434**, and extra traffic from resends on two equal links at 84% load dropped from **10.7% → 0.1%**.

### Did Fallback Survive?

Yes — that was the whole reason to keep link `c` plugged in. When `a` and `b` were cut from `t = 20 s` to `50 s` (4 runs per build):

- SRT session stayed alive in **4/4 runs** on both builds.
- Picture came back in **2.15–2.48 s** on `19e470d` (vs. `2.21–2.46 s` on `a6a4322`; earlier in the initial report, having *no* link left required ~14 s and a new session).
- Whole-run SRT retransmissions dropped from **6.1–8.7%** to **2.4–2.7%**.

Because link `c` stayed alive without flooding the bond, the reporter closed out the standby-flag request pending real-modem testing.

## Honest Caveats Before You Deploy

PR #43 is explicit about what is **not** proven yet:

- **All results are simulated.** Neither the `srtla_send` CI simulator nor the reporter's container shaper ran over real LTE/5G/EDGE modems or against BELABOX Cloud.
- **High load + short reorder window:** In the simulator, two links above 90% load with a receiver waiting only 80 ms for reordered packets went from 0% loss to `0.4–2.6%`.
- **Overloaded + 2% loss edge case:** An overloaded link paired with a 2%-loss link still loses packets at high rates (at 500 pkt/s, `1,272 → 1,177` lost is within simulation noise).

The takeaway for anyone operating multi-link SRTLA encoders (IRL backpacks, RK3588 field rigs, mobile robotics telemetry) isn't "upgrade blindly." It's: **watch per-link sent rate vs. ACK-confirmed throughput, and watch SRT retransmit share whenever a weak backup modem is attached.** If you see a struggling link pulling megabits while healthy links saturate, a sent-rate cap or cross-link resend accounting bug is the first place to look.

---

*Related reading: [BELABOX on RK3588 DIY pitfalls](/2026/12/10/belabox-rk3588-diy-pitfalls.html) · [SRT latency: 120 ms default vs. RTT multiplier](/2026/12/16/srt-latency-rtt-multiplier.html) · [SRT 1316-byte payloads over cellular and WireGuard](/2026/12/21/srt-mtu-payloadsize-cellular-vpn.html)*

### Need Help With Multi-Link or SRT/SRTLA Setup?

If you're debugging cellular bonding, RK3588 encoding, SRT/SRTLA tuning, or industrial/robotics video backhaul, PlayYan offers remote technical consulting (preliminary scoping is free; implementation and deep diagnosis are paid — reference starting rates, adjusted by scope, no unverified guarantees):

- Log & config diagnosis: **from $49**
- Hardware selection + BOM report: **from $49**
- Standard remote setup: **from $99**
- Deep troubleshooting: **from $149**
- Private receiver deployment: **from $199**

Reach out via email at **coolyan2012@gmail.com** or DM **@coolyan2012** on X.
