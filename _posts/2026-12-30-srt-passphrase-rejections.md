---
layout: post
title: "SRT won't connect? Read the reject reason: it's often the passphrase"
date: 2026-12-30 12:00:00 +0800
tags: [srt, streaming, irl-streaming, troubleshooting, multi-link]
description: "BADSECRET, UNSECURE, and the 'connected but no picture' trap. How SRT handles passphrases at handshake, compiled from the official Haivision/srt docs."
image: /assets/2026-12-30-srt-passphrase-rejections/cover_4x5.png
---

![SRT passphrase handshake outcomes, schematic](/assets/2026-12-30-srt-passphrase-rejections/cover_4x5.png)

*Schematic compiled from the public Haivision/srt documentation. Not a bench test.*

When an SRT link refuses to come up, the usual reflex is to blame the network. Raise latency, change the port, try another SIM, restart the relay. Sometimes that's right. But a lot of the time the link is being refused on purpose, during the handshake, and SRT already told you why.

This post walks through the encryption part of that, because it's the one I see confused most often. Everything here comes from the official SRT docs (links at the end). I haven't run a lab test for this post, so treat it as a reading guide, not a measurement.

## The four cases

Since SRT 1.3.0 (the "HSv5" handshake), both ends compare their encryption settings before the connection is accepted. With default settings there are four outcomes:

| Caller | Listener | Result |
|---|---|---|
| no passphrase | no passphrase | connects, unencrypted |
| passphrase A | passphrase A | connects, encrypted |
| passphrase A | passphrase B | rejected: `SRT_REJ_BADSECRET` |
| passphrase A | no passphrase | rejected: `SRT_REJ_UNSECURE` |

The docs define the two reject codes plainly. `SRT_REJ_BADSECRET`: "Both parties have defined a passphrase for a connection, but they differ." `SRT_REJ_UNSECURE`: "Only one connection party has set up a password."

So if your log shows one of those, stop touching latency. The network is fine. The settings don't match.

## Why "I set it on the server" fails

A common mental model comes from web logins: the server has the password, the client proves it knows it. SRT doesn't work like that. The `SRTO_PASSPHRASE` docs say that since bidirectional support was added, "there's no distinction between 'service party that defines the password' and 'client party that is required to set matching password' - both parties are equivalent".

Combine that with `SRTO_ENFORCEDENCRYPTION`, which defaults to **true**. With it on, both sides must have the same passphrase, or both must have none. Set it on only the receiver and you get `SRT_REJ_UNSECURE`, every time.

## The passphrase length rule

The passphrase must be **10 to 80 characters**. That's in the option table and the description. If an app lets you type an 8-character password, don't assume SRT accepted it. Different apps handle a bad value differently (some reject the setting, some may log an error), so the safe habit is simply: use 10+ characters, and type the identical string on both ends.

A small practical tip: avoid characters that need escaping in URLs if you pass the passphrase in an `srt://` URL query string. A stray `&` or `#` can cut the string, and then the two ends really do have different passphrases.

## The trap: turning enforcement off

There's a switch that makes the reject go away: set `SRTO_ENFORCEDENCRYPTION` to false. It only works if it's false **on both sides**. Then the connection is allowed even with mismatched or one-sided passphrases.

That sounds helpful. Read what the docs say happens next:

- If the sender set a passphrase, packets are encrypted, "and the receiver can't decrypt them and doesn't deliver them to the application".
- If the sender set no passphrase, packets go unencrypted and are delivered.

So in the bad case you swap a clear reject code for a link that looks up, shows traffic, and gives you no picture. For field streaming, that's worse. You'll spend an hour looking at bitrate graphs. The docs frame this option as something for setups where you know both parties and want to report a decryption problem separately. Unless that's you, I'd leave enforcement on and let the handshake fail loudly.

## Key length: set it on one side

`SRTO_PBKEYLEN` picks the AES key size: 16 (AES-128), 24 (AES-192) or 32 (AES-256). Default is 0, which means "not advertised", and the effective value is 16 when neither side sets it.

The docs describe the intended patterns:

- **One-way stream:** set it on the sender, leave the receiver at 0. The receiver learns it from the handshake.
- **Caller-listener, bidirectional:** set it on only one side, either the listener (the service decides) or the caller (clients decide).
- **Rendezvous:** set the same value on both, or leave both at default.

Setting it on both ends with different values is the case the docs call "unwanted behavior". If you want AES-256 on a contribution link, set it once, on the side that owns the policy.

## Old peers behave differently

Peers older than SRT 1.3.0 use the old HSv4 handshake. With those, the connection can't be rejected at connect time, because keys are exchanged after the link is up. The sender decides whether to keep the connection; data packets sent before the key reaches the receiver can't be decrypted and are dropped, even if the passphrases match. If you have very old hardware encoders in the chain, expect a few seconds of nothing at the start, and look at the key-material state in stats rather than at the reject log.

There's real ongoing work in this area: issue #1977 ("HSv5 accepts HSv4 connection with bad passphrase") was closed this month, and PR #3488 hardened the reaction to HSv4 encryption failure. If you run a self-built SRT library, it's worth staying current.

## A short checklist

When SRT won't connect:

1. **Read the reject reason.** In code, `srt_getrejectreason()`. In tools, look for `SRT_REJ_*` in the log.
2. **BADSECRET?** Passphrases differ. Retype both. Check URL escaping.
3. **UNSECURE?** Only one side has a passphrase. Add it to the other, or remove it from both.
4. **Length:** 10–80 characters.
5. **Key length:** set on one side only, unless rendezvous.
6. **Connected but no picture?** Check whether someone turned enforced encryption off on both ends.
7. Only then move on to caller/listener mode, firewall, stream ID, and latency.

The same logic applies when SRT runs under a bonding layer like SRTLA: the SRT session at the receiver still does this handshake, so a passphrase mismatch looks like "the bond never comes up", not like a bad modem.

## Sources

- Haivision/srt, API socket options: [SRTO_PASSPHRASE, SRTO_ENFORCEDENCRYPTION, SRTO_PBKEYLEN](https://github.com/Haivision/srt/blob/master/docs/API/API-socket-options.md)
- Haivision/srt, [rejection codes](https://github.com/Haivision/srt/blob/master/docs/API/rejection-codes.md)
- [Haivision/srt#1977](https://github.com/Haivision/srt/issues/1977), [#1460](https://github.com/Haivision/srt/issues/1460), [PR #3488](https://github.com/Haivision/srt/pull/3488)

---

*If you're stuck on an SRT, SRTLA or multi-link streaming setup and want a second pair of eyes on logs and config, I do remote reviews: log and config diagnosis from $49, remote setup from $99. Email coolyan2012@gmail.com or DM [@coolyan2012](https://x.com/coolyan2012). No promises before I've seen the logs.*
