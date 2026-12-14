---
layout: post
title: "SO-101 Won't Move? A Troubleshooting Checklist From the LeRobot Issue Tracker"
date: 2026-12-14 10:00:00 +0800
tags: [robotics, lerobot, so-101, feetech, sts3215, troubleshooting, calibration]
description: "Symptom, likely cause, check: a five-layer SO-101 troubleshooting checklist (power, serial, motor IDs, calibration, bus reads), each row linked to the public LeRobot GitHub issue that documents it."
image: /assets/2026-12-14-so101-troubleshooting/cover_4x5.png
---

*PlayYan Robotics Lab, compiled from public sources. There is no SO-101 on the PlayYan bench. Nothing below is a hands-on test or a measurement. It's a reading of the official LeRobot docs and the public GitHub issue tracker, checked on 2026-12-14, with links so you can verify every line.*

![Schematic: SO-101 troubleshooting checklist, ordered power, serial, IDs, calibration, bus reads](/assets/2026-12-14-so101-troubleshooting/cover_4x5.png)

## The arm usually isn't broken

The [last Robotics Lab post](/2026/12/09/why-a-299-robot-arm-isnt-plug-and-play.html) mapped the five layers that have to line up before an SO-101 moves: power, USB serial, motor IDs, calibration and a teleop loop that survives bad packets. This one is the practical half: when something goes wrong, what does it look like, what usually causes it, and what do you check?

Reading through the LeRobot issues, a pattern stands out. Error messages that look like software bugs, "motor not found", "Incorrect status packet!", "Failed to sync read", often turn out to have a physical cause: a power supply that lies about its voltage, a servo of the wrong voltage class, old servo firmware, a cable that came loose. The software reports the bus went quiet. It can't tell you why.

That's the reason for the order below. Each layer depends on the one before it, so a fault low down shows up as a confusing error higher up. Start at power and work up. Don't start by editing Python.

## The checklist

| Layer | Symptom | Likely cause | Check | Source |
|---|---|---|---|---|
| 1. Power | No motor answers on any baud rate; `Motor 'gripper' (model 'sts3215') was not found` | Supply voltage wrong. One user's "12V" adapter measured 16 V and the servos went into protection | Measure the supply at the board with a multimeter; confirm the board has external power | [#3394](https://github.com/huggingface/lerobot/issues/3394) |
| 1. Power | `[TxRxResult] Incorrect status packet!`, red LED flashing on each servo | 7.4 V STS3215 servos powered at 12 V (overvoltage alarm) | Match the supply to the servo version you actually received | [#1010](https://github.com/huggingface/lerobot/issues/1010) |
| 2. Serial | Board plugged in but the port never appears on Ubuntu/Pop!_OS | `brltty` claims the CH341 USB-serial chip | Check `dmesg`; remove or disable brltty | [#497](https://github.com/huggingface/lerobot/issues/497) |
| 2. Serial | Errors at the first `lerobot-setup-motors` step | Loose power, USB or 3-pin cable; Waveshare jumpers not on channel B | Reseat all three cables; set both jumpers to B (USB) | [SO-101 docs](https://huggingface.co/docs/lerobot/so101) |
| 3. IDs / firmware | `Incorrect status packet!` even with correct power | Servo firmware 3.9 where 3.10 was needed | Connect one servo at a time in FT SCServo Debug (or FT_SCServo_Debug_Qt on Linux/macOS); read ID, baud, firmware | [#1010](https://github.com/huggingface/lerobot/issues/1010) |
| 3. IDs / firmware | One joint "partially stiff" and not responding after recalibrating on another computer | Unresolved; ID/baud change or servo protection are plausible but unconfirmed | Same one-servo check; power-cycle | [#2693](https://github.com/huggingface/lerobot/issues/2693) (open) |
| 4. Calibration | `ValueError: Magnitude 2073 exceeds 2047` during calibration | Position overflow bug in older versions | Upgrade (fixed by PR #3373) | [#3193](https://github.com/huggingface/lerobot/issues/3193), [PR #3373](https://github.com/huggingface/lerobot/pull/3373) |
| 4. Calibration | Leader and follower wrist_roll don't agree | wrist_roll's zero is wherever it sits when calibration starts | Put both arms in the same pose before calibrating | [#3193](https://github.com/huggingface/lerobot/issues/3193) |
| 4. Calibration | Joint drives away from its goal on the first move after calibration | Hidden one-turn (4096-tick) offset inside the STS3215 | Power-cycle the arm after calibrating | [#5324](https://github.com/huggingface/lerobot/issues/5324) (open) |
| 5. Bus reads | `Failed to sync read 'Present_Position' ... Incorrect status packet!` mid-teleop | Older versions aborted the loop on a single bad packet | Upgrade (PR #4207 adds `num_read_retries`, default 2); if it persists, go back to layers 1 and 2 | [#3131](https://github.com/huggingface/lerobot/issues/3131), [PR #4207](https://github.com/huggingface/lerobot/pull/4207) |
| 5. Bus reads | `Failed to sync read ... There is no status packet` | Reported fixes in the thread: more read retries, a correct 12 V supply for 12 V servos, starting from a mid pose | Upgrade first, then check supply voltage | [#1252](https://github.com/huggingface/lerobot/issues/1252) (open) |

## Layer by layer

### 1. Power: measure, don't trust the label

Two of the clearest cases in the tracker are power problems that looked like software problems. In [#3394](https://github.com/huggingface/lerobot/issues/3394), `lerobot-setup-motors` couldn't find a single STS3215 at any baud rate, even with each motor tested alone. The serial port worked fine. A later commenter reported the same symptom and found, with a multimeter, that their adapter was putting out about 16 V instead of 12 V, enough to push the servos into protection mode. The maintainer's closing note says that when every motor times out on every baud rate, it's almost always hardware.

In [#1010](https://github.com/huggingface/lerobot/issues/1010), the reporter had been shipped 7.4 V servos and powered them at 12 V, which triggered an overvoltage alarm. STS3215 comes in both 7.4 V and 12 V versions, and kits differ. A user in [#1252](https://github.com/huggingface/lerobot/issues/1252) had the opposite problem: 12 V servos on a 5 V supply. The check takes a minute. Find out which version you have and put a meter on the supply.

### 2. Serial: is the port really yours?

The SO-101 docs' troubleshooting section is short and worth following literally: power cable, USB cable, the 3-pin cable from the board to the motor, and on Waveshare boards, both jumpers on channel B (USB). On Ubuntu-family distros there's another trap documented in [#497](https://github.com/huggingface/lerobot/issues/497): the `brltty` braille service grabs the CH341 serial interface, and the port never shows up.

### 3. IDs and firmware: one servo at a time

New servos ship with the same default ID, which is why the setup script configures them one by one. When something is off at this layer, the most useful tool in the issues is Feetech's FT SCServo Debug (or the community [FT_SCServo_Debug_Qt](https://github.com/Kotakku/FT_SCServo_Debug_Qt) port for Linux and macOS). Connect a single servo and read its ID, baud rate and firmware version. In #1010 the firmware was 3.9 instead of 3.10, and updating it, together with correct power, cleared the error. Another commenter in that thread confirmed the same fix on Ubuntu. If a servo doesn't show up at any ID or baud rate on its own, with a known-good cable and supply, you can start suspecting the servo itself.

### 4. Calibration: align first, power-cycle after

[#3193](https://github.com/huggingface/lerobot/issues/3193) combined two problems: a crash (`Magnitude 2073 exceeds 2047`), fixed in [PR #3373](https://github.com/huggingface/lerobot/pull/3373), and leader and follower wrist_roll zeros that didn't match. The second isn't a bug as such. wrist_roll's zero is wherever the joint sits when calibration starts, so put both arms in the same pose first.

Still open as of today: [#5324](https://github.com/huggingface/lerobot/issues/5324). The reporter found that an STS3215 can keep a hidden one-turn offset after calibration. The normal position reading looks right, but the multi-turn position is off by 4096 ticks, and the joint moves unexpectedly at startup. Rewriting the calibration didn't clear it. A RESET command or a power cycle did. A second user reported the same thing on a different joint. Until that's resolved, power-cycling after calibration is a cheap habit.

### 5. Bus reads: upgrade, then go back down the stack

`Failed to sync read 'Present_Position'` is probably the most familiar SO-101 error. In older versions, one corrupted status packet ended the teleop loop. [PR #4207](https://github.com/huggingface/lerobot/pull/4207), merged in July 2026, added `num_read_retries` (default 2) to the SO leader and follower. [#4282](https://github.com/huggingface/lerobot/issues/4282) did the same for LeKiwi. Before that, people in [#1252](https://github.com/huggingface/lerobot/issues/1252) were editing the source to pass `num_retry=3`.

Retries cover occasional bad packets. They don't fix a bus that's failing all the time. If the error keeps coming back on a current version, treat it as a symptom and go back to layers 1 and 2. In #1252 one user's fix was the correct supply voltage, and another's was starting from a mid pose.

## What this checklist is and isn't

It's compiled from a dozen public threads and the official docs, checked on 2026-12-14. It isn't a hands-on test. We haven't reproduced any of these faults, and the "likely cause" column reflects what reporters and maintainers wrote, not something we measured. Some threads are still open, and some fixes worked for one person and may not work for you. Issue states and code change, so check the links.

If you've hit a fault that isn't here, the LeRobot issue tracker is the right place to report it, with your version, servo model, supply voltage and the full error text.

## Tools and help

If you want to run the boring checks without doing them by hand, [so101-doctor](https://github.com/coolyan2012/so101-doctor) is a free diagnostic CLI for SO-100/SO-101 arms and LeRobot (servo bus, calibration, cameras, datasets). It writes a JSON report you can attach to an issue.

If you're still stuck, the README has a "Need hands-on help?" section describing paid help, with scope and price agreed up front. Contact coolyan2012@gmail.com or [@coolyan2012 on X](https://x.com/coolyan2012).

## References

- LeRobot SO-101 documentation: https://huggingface.co/docs/lerobot/so101
- #3394 Motor 'gripper' not found (closed): https://github.com/huggingface/lerobot/issues/3394
- #1010 Incorrect status packet (closed): https://github.com/huggingface/lerobot/issues/1010
- #497 brltty and CH341 (closed): https://github.com/huggingface/lerobot/issues/497
- #2693 Wrist Roll motor not responding (open): https://github.com/huggingface/lerobot/issues/2693
- #3193 wrist_roll calibration (closed): https://github.com/huggingface/lerobot/issues/3193
- PR #3373 Feetech position overflow fix: https://github.com/huggingface/lerobot/pull/3373
- #5324 STS3215 one-turn offset (open): https://github.com/huggingface/lerobot/issues/5324
- #3131 SO-101 follower disconnects during teleoperation (closed): https://github.com/huggingface/lerobot/issues/3131
- #1252 Failed to sync read, no status packet (open): https://github.com/huggingface/lerobot/issues/1252
- PR #4207 retry transient Feetech reads: https://github.com/huggingface/lerobot/pull/4207
- #4282 LeKiwi equivalent (closed): https://github.com/huggingface/lerobot/issues/4282

*The image in this post is a code-drawn schematic, not a photo of a real device.*
