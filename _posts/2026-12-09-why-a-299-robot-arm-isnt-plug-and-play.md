---
layout: post
title: "Why a $299 Robot Arm Isn't Plug-and-Play (SO-101 / LeRobot)"
date: 2026-12-09
tags: [robotics, lerobot, so-101, feetech, teleoperation, calibration]
description: "A $299 SO-101 leader/follower set buys you hardware, not a working system. Power, USB serial, motor IDs, calibration and bus reads all have to line up first. Compiled from the LeRobot docs and public GitHub issues."
---

*PlayYan Robotics Lab, compiled from public sources. There is no SO-101 on the PlayYan bench. Nothing below is a hands-on test or a measurement. It's a reading of the official docs and the public GitHub issue tracker, with links so you can check every claim.*

![Concept diagram: the five layers between unboxing an SO-101 and a working teleop loop](/assets/2026-12-09-so101/diagram_layers_4x5.png)

## The price tag is real. "Plug-and-play" isn't.

The SO-101 is the open-source arm most people meet through Hugging Face's LeRobot. On 2026-12-09, one kit vendor, WowRobo, lists an **assembled SO-101 set (one leader arm, one follower arm and a camera) at $299**, an unassembled kit at $259 and a parts-only package at $199 ([listing](https://shop.wowrobo.com/products/so-arm101-diy-kit-assembled-version-1)). Shipping and import duties are extra. The official [SO-ARM100 repository](https://github.com/TheRobotStudio/SO-ARM100) lists a DIY bill of materials for a leader plus follower at $229.88 in its US column, before you print the plastic.

For that money, a teleoperated arm that can record demonstrations for an imitation-learning policy is remarkable. But the vendor line "no assembly required, just unpack, set up" hides most of the work in the words *set up*. "Assembled" means the plastic and the servos are screwed together. It doesn't mean the system works.

The takeaway: **what you buy for $299 is parts that are known to work together, not a finished product.** Making them work is the actual project. That isn't a criticism. It's how open hardware works, and it's why the SO-101 is a good place to learn. You just have to budget for it.

Here are the five layers that all have to line up before the arm does anything useful, and the public evidence for where each one breaks.

## Layer 1: Power, and which servo you actually got

Every joint is a Feetech STS3215 serial bus servo. The SO-ARM100 README notes they come in **two voltage versions**: 7.4 V, and 12 V with more torque. The 12 V version needs a **12 V, 5 A+ supply** instead of the 5 V one, and the SO-101 leader arm is always the 7.4 V version. The follower uses six 1/345-geared servos. The leader mixes 1/345, 1/191 and 1/147 gearing so it can hold its own weight and still move easily by hand ([LeRobot SO-101 docs](https://huggingface.co/docs/lerobot/so101)).

So the first thing to check isn't software at all. Do the supply voltage, the servo version and the gear ratio on each joint match what the docs expect? A mismatch here can show up much later as a "software" bug: a weak joint, a leader arm that sags, or a bus that drops out under load.

## Layer 2: USB serial, the part nobody budgets for

The servos sit on a half-duplex serial bus behind a small driver board, which shows up on your computer as a USB serial port. The LeRobot docs include a whole step just for this: run `lerobot-find-port`, unplug and replug to see which port is which arm, and on Linux possibly run `sudo chmod 666 /dev/ttyACM0` to get access. If you use the Waveshare driver board, the docs say **both jumpers must be on channel B (USB)**.

There's also a classic Linux trap. [LeRobot issue #497](https://github.com/huggingface/lerobot/issues/497) documents `brltty`, a braille-display service preinstalled on Ubuntu-family distributions, claiming the CH341 USB-serial interface on a servo driver board. The port appears and then vanishes. The fix is to remove that service, but you have to know to look in `dmesg` first.

None of this has anything to do with robotics, and all of it stops the robot.

## Layer 3: Motor IDs and baud rate

Every servo on the bus needs a unique ID, and all of them have to agree on the baud rate. Per the docs, new motors usually ship with the same default ID, 1. `lerobot-setup-motors` therefore walks you through connecting **one motor at a time** and writes the ID and baud rate for each, gripper first. The docs repeat the warning to check cabling at each step, because the power cable can come loose while you handle the board.

An assembled kit should arrive with IDs already set. Still, if you ever swap a servo or reuse motors from another robot, you're back here. A wrong ID or baud rate looks exactly like a dead motor.

## Layer 4: Calibration is part of the data

Calibration is where the SO-101 stops being a toy. The docs explain why: calibration makes the **leader and follower report the same values in the same physical pose**, and that is what lets a neural network trained on one robot run on another. The procedure is to put every joint in the middle of its range, press Enter, then sweep each joint through its full range.

The wrist roll joint shows how fragile this can be. [LeRobot issue #3193](https://github.com/huggingface/lerobot/issues/3193), "so101 wrist_roll calibration broken in new version: leader/follower zero points don't correspond", reported two problems in v0.5.1:

1. Calibration crashed with `ValueError: Magnitude 2073 exceeds 2047` if `wrist_roll` wasn't already near its raw center before you started.
2. Even when calibration succeeded, the leader and follower had to be rotated to **different physical positions** to reach that center, so their zero points didn't match and teleoperation of the wrist came out wrong.

A maintainer said the crash was fixed in [PR #3373](https://github.com/huggingface/lerobot/pull/3373) ("fix(feetech): motor position readings overflow"). The follow-up comments are the useful part: the wrist roll's zero is simply **wherever the joint sits when calibration starts**, so you need to align both arms carefully before you begin. One user with a different kit revision still saw roughly a half-turn offset and fixed it with a vendor tool.

Two newer, still-open threads point the same way. [Issue #5324](https://github.com/huggingface/lerobot/issues/5324) reports an STS3215 keeping a hidden one-turn (4096-tick) offset after calibration, which caused unexpected movement at startup and was cleared by a power cycle. [Issue #5329](https://github.com/huggingface/lerobot/issues/5329) proposes that datasets record each robot's calibration and servo gains. In other words, calibration is part of your data, not a one-time setup chore.

## Layer 5: The teleop loop has to survive a bad packet

Once everything is configured, the control loop reads every servo position many times a second with a bus "sync read". The common failure looks like this:

```
ConnectionError: Failed to sync read 'Present_Position' on ids=[...] after 1 tries.
```

[Issue #3131](https://github.com/huggingface/lerobot/issues/3131) describes an SO-101 follower that disconnected a few seconds into teleoperation with this error, even after recalibrating, checking IDs, replacing the power supply and rechecking the wiring. (That build used non-stock servos, which is a reminder that kits vary.) [PR #4207](https://github.com/huggingface/lerobot/pull/4207), merged in July 2026, added a `num_read_retries` setting (default 2) to the SO leader and follower, so a single corrupted Feetech status packet no longer kills the loop. [Issue #4282](https://github.com/huggingface/lerobot/issues/4282) then found the same gap in LeKiwi, the mobile base.

The lesson: on a cheap serial bus, **transient errors are normal**, so the software has to expect them. If you're on an older LeRobot version, upgrading may fix a problem you've been blaming on cables.

## What to budget if you're buying one

This is advice, not a measurement:

- **Time.** Plan for setup and debugging to be an afternoon at best and several sessions at worst. Read the SO-101 docs page end to end before you plug anything in.
- **A Linux checklist.** Know which port belongs to which arm, check permissions, check `dmesg` for `brltty`, and pin ports with `/dev/serial/by-id` paths.
- **Version awareness.** Note your LeRobot version (v0.7.0 was the latest release on 2026-12-09) and search the issue tracker for your exact error string before changing hardware.
- **Calibration discipline.** Align the leader and follower in the same pose before calibrating, keep the calibration files, and redo them whenever you swap a servo.
- **Spare parts.** A spare servo of each gear ratio and a spare 3-pin cable cost little next to a week of waiting.

None of this makes the SO-101 a bad buy. A $299 arm that can feed a real imitation-learning pipeline is a big deal. It just isn't an appliance. The integration work is what you're really buying into, and once you've done it, you understand your robot.

*Next in this series: an SO-101 troubleshooting checklist, then the full pipeline from teleoperation to ACT training.*

## References

- WowRobo SO-ARM101 kit listing (prices checked 2026-12-09): https://shop.wowrobo.com/products/so-arm101-diy-kit-assembled-version-1
- TheRobotStudio / SO-ARM100 (BOM, servo versions, vendors): https://github.com/TheRobotStudio/SO-ARM100
- LeRobot SO-101 documentation: https://huggingface.co/docs/lerobot/so101
- LeRobot issue #3193 (wrist_roll calibration, zero mismatch): https://github.com/huggingface/lerobot/issues/3193
- LeRobot PR #3373 (Feetech position reading overflow fix): https://github.com/huggingface/lerobot/pull/3373
- LeRobot issue #3131 (sync read failures during teleop): https://github.com/huggingface/lerobot/issues/3131
- LeRobot PR #4207 (retry transient Feetech read errors): https://github.com/huggingface/lerobot/pull/4207
- LeRobot issue #4282 (same gap in LeKiwi): https://github.com/huggingface/lerobot/issues/4282
- LeRobot issue #497 (brltty and CH341 serial on Linux): https://github.com/huggingface/lerobot/issues/497
- LeRobot issue #5324 (STS3215 one-turn offset after calibration): https://github.com/huggingface/lerobot/issues/5324
- LeRobot issue #5329 (record calibration with datasets): https://github.com/huggingface/lerobot/issues/5329

*Images in this post are concept illustrations, not photos of a real device.*
