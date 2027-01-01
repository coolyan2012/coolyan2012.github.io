---
layout: post
title: "SO-101: find-port sees the arm, setup-motors can't connect. Here's how to narrow it down"
date: 2027-01-01 12:00:00 +0800
tags: [so-101, lerobot, robotics, troubleshooting, linux, serial]
description: "lerobot-find-port lists /dev/ttyACM0 but lerobot-setup-motors fails. Split it into path, access, and bus, and let the first error tell you which layer broke. Compiled from the LeRobot docs and a current GitHub issue."
image: /assets/2027-01-01-so101-port-found-wont-open/cover_4x5.png
---

![Three layers between "port found" and "motors answer", schematic](/assets/2027-01-01-so101-port-found-wont-open/cover_4x5.png)

*Schematic compiled from the public LeRobot docs and GitHub issue #5939. It's not a bench test, and no SO-101 was used to write it.*

On December 30 someone opened [lerobot issue #5939](https://github.com/huggingface/lerobot/issues/5939) with a short question: `lerobot-find-port` finds the SO-101 adapter at `/dev/ttyACM0`, but `lerobot-setup-motors` can't connect to it. No log was attached.

This is one of the most common places a new SO-101 build stalls. It's confusing because the first tool seems to say everything is fine. It isn't saying that, though. `find-port` only tells you the operating system enumerated a USB serial device. Getting a motor to answer takes three more things: the right name, permission to open it, and a live servo bus behind it.

So don't treat "can't connect" as one problem. Split it into three layers and check them in order. The first exception in the traceback usually tells you which layer failed.

## What the two commands actually do

From the [SO-101 guide](https://huggingface.co/docs/lerobot/so101):

- `lerobot-find-port` lists serial ports, asks you to unplug the adapter, and reports the port that disappeared. That's your arm's port.
- `lerobot-setup-motors --robot.type=so101_follower --robot.port=<port>` then asks you to connect **only the gripper motor** and press Enter. It writes an ID and baudrate to that one motor, then moves on to the next.

So the first command never sends anything to a servo. The second one does. Many "connect" failures only show up when something finally tries to talk to the bus.

## Layer 1: path. Is it the same name right now?

This sounds too simple, but check it first because it's the cheapest.

- **Typos.** The issue says `/dev/tty/ACM0`. The right Linux name is `/dev/ttyACM0`, with no slash between `tty` and `ACM0`. A reply in the thread asked whether the extra slash was in the actual command too. We don't know yet, but it's exactly the kind of thing to check.
- **Renumbering.** Port numbers aren't fixed. Unplug and replug, or add the leader arm, and ACM0 can become ACM1. The guide's example output shows two ports, `/dev/ttyACM0` and `/dev/ttyACM1`, for a two-arm setup.
- **Different environment.** If you ran `find-port` on the host and setup inside a container or another venv, the names may not match.

**Check:** run `python -m serial.tools.list_ports` in the same shell where you run setup ([pyserial tools docs](https://pyserial.readthedocs.io/en/latest/tools.html)). Compare it with your `--robot.port` argument character by character.

**Typical error:** `No such file or directory` (errno `ENOENT`, see [errno(3)](https://man7.org/linux/man-pages/man3/errno.3.html)).

On Linux, `/dev/serial/by-id/` usually has a stable symlink named after the adapter's USB serial number. Using that path instead of `ttyACMn` keeps a replug from silently sending commands to the wrong arm.

## Layer 2: access. Can this user and this shell open it?

The name is right, but the open still fails.

- **Permissions.** The SO-101 guide says that on Linux you *"might need to give access to the USB ports"* with `sudo chmod 666 /dev/ttyACM0`. That works until the device is re-created on the next replug. The longer-lasting fix on Debian/Ubuntu-style systems is to add your user to the group that owns the device, usually `dialout`, then log out and back in. Check with `ls -l /dev/ttyACM0` and `groups`.
- **Port busy.** Only one program should own the bus. A second terminal still running teleoperation, a serial monitor, or a crashed Python process that didn't exit can hold it. `fuser /dev/ttyACM0` (or `lsof /dev/ttyACM0`) shows the PID.
- **The device never reached your environment.** Docker doesn't pass host serial devices through by default. You need `--device /dev/ttyACM0` ([docker run reference](https://docs.docker.com/reference/cli/docker/container/run/#device)). On WSL2, USB devices have to be attached to the Linux side with usbipd first ([Microsoft: Connect USB devices](https://learn.microsoft.com/en-us/windows/wsl/connect-usb)).

**Typical errors:** `Permission denied` (`EACCES`) or `Device or resource busy` (`EBUSY`).

## Layer 3: bus. The port opens, but do the motors answer?

If the serial port opens and you then get a timeout, or an error saying no motor responded, the USB side is fine. The problem is downstream.

- **Servo power.** The Feetech servos get power from the adapter board's supply, not from USB. If that's off, USB still enumerates the board and `find-port` still works, but nothing answers.
- **One motor at a time.** The guide is explicit: during setup, the gripper motor should be *"the only motor connected to the board"* and not daisy-chained to others. New motors usually share default ID 1. With several connected, they can't be told apart.
- **Cables.** The guide's own troubleshooting note for this step is to check your cables and make sure they're plugged in properly. Reseat both ends of the 3-pin lead.

**Typical errors:** a read/write timeout or "no status packet" style message after the port has opened.

## Why the first exception matters

Long Python tracebacks bury the useful line. The last line is often a generic "failed to connect". Scroll up to the first underlying `OSError` or `SerialException` and read the errno:

| What you see first | Layer | First thing to try |
|---|---|---|
| No such file or directory | Path | `list_ports`, fix the name, use `/dev/serial/by-id/` |
| Permission denied | Access | `dialout` group or chmod, then re-login |
| Device or resource busy | Access | `fuser`, close the other program |
| Port opens, then timeout / no response | Bus | Power, one motor, cables |

The reply in #5939 makes the same split between "Permission denied" (device access) and a motor timeout after the port opens. That's the point: the two look alike from the outside and need completely different fixes.

## What to post if you ask for help

If you open an issue or ask on Discord, this gets you an answer much faster than "can't connect":

1. The exact command you ran.
2. The first exception and errno, with personal paths removed.
3. `python -m serial.tools.list_ports`, `ls -l /dev/ttyACM*`, and `groups`.
4. Whether servo power is on and how many motors were connected.
5. Host, container, or WSL2.

## A free tool, and where it stops

I maintain [so101-doctor](https://github.com/coolyan2012/so101-doctor), a free checker for SO-101 setups. It checks the environment, packages, calibration files, and datasets, and it can probe a serial port or camera if you ask it to. To be clear: those serial and camera probes **still need real-hardware validation**, and a passing report doesn't mean an arm is safe to enable torque on.

If you've gone through the three layers and you're still stuck, the README has a "Need hands-on help?" section with a paid remote review option. I'm not promising a fix. It's a second pair of eyes on your logs and setup.

## Sources

- LeRobot issue #5939, "lerobot-setup-motors cannot find port": https://github.com/huggingface/lerobot/issues/5939
- LeRobot SO-101 guide (find-port, setup-motors, chmod note, one-motor rule): https://huggingface.co/docs/lerobot/so101
- pyserial `serial.tools.list_ports`: https://pyserial.readthedocs.io/en/latest/tools.html
- Linux errno(3): https://man7.org/linux/man-pages/man3/errno.3.html
- docker run `--device`: https://docs.docker.com/reference/cli/docker/container/run/#device
- Microsoft, Connect USB devices to WSL: https://learn.microsoft.com/en-us/windows/wsl/connect-usb
