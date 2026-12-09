---
layout: post
title: "Camera and IMU Time Sync on Linux: PPS, PTP Hardware Clocks and Hardware Timestamps"
date: 2026-12-09
tags: [time-sync, pps, ptp, linuxptp, embedded-linux, sensors, robotics]
description: "How to get camera frames and IMU samples onto one timeline on embedded Linux: why software timestamps drift, PPS, PHCs, ptp4l/phc2sys/ts2phc and chrony."
---

Sensor fusion code assumes a camera frame and an IMU sample stamped "t = 12.345678 s" happened at the same instant. On a typical embedded Linux system that assumption is wrong by an amount you don't know and that changes with load. This post covers where timestamp error comes from, and the standard Linux tools for building a common time base: PPS, PTP hardware clocks (PHCs), and hardware timestamping.

## Where timestamp error comes from

Suppose a driver stamps each sample when the data arrives in userspace. The stamp now includes:

- **Sensor-internal latency**: exposure time and readout for a camera, filter group delay for an IMU.
- **Transport latency**: USB, MIPI CSI, I2C/SPI transfer time, and buffering.
- **Interrupt and scheduling latency**: variable, and worse under CPU load.
- **Clock domain differences**: the sensor's own oscillator, the SoC's clock, and maybe a second computer's clock, all drifting relative to each other.

Fixed offsets can be calibrated out. Variable latency and drift can't. The way to deal with them is to timestamp as close to the physical event as possible, in hardware, against a clock that's disciplined to a shared reference.

## The building blocks

**PPS (pulse per second).** A GNSS receiver (or a master clock) outputs a pulse aligned to the start of each second. Linux's PPS subsystem timestamps the pulse edge in the interrupt handler and exposes it as `/dev/ppsN`. A PPS on its own tells you *when* a second starts, not *which* second; you pair it with time-of-day from NMEA sentences or NTP.

**PHC (PTP hardware clock).** Many Ethernet MACs and PHYs contain a free-running hardware clock that can timestamp packets, and on some parts also timestamp external pin events or generate periodic outputs. Linux exposes these as `/dev/ptpN`.

**Hardware timestamping.** The NIC stamps packets with its PHC time at the MAC/PHY, removing the stack's variable latency. That's what makes PTP (IEEE 1588) accurate.

**linuxptp tools:**

- `ptp4l`: runs PTP over the network, syncing a PHC to a grandmaster (or serving as one).
- `phc2sys`: syncs between a PHC and the system clock (`CLOCK_REALTIME`) in either direction.
- `ts2phc`: syncs a PHC to external timestamps, such as a 1-PPS on a PHC input pin.

## Step 1: check what your hardware supports

```sh
ethtool -T eth0
```

Look for `hardware-transmit`, `hardware-receive` and `hardware-raw-clock` capabilities, and a `PTP Hardware Clock: N` line. If it says `none`, that interface can only do software timestamping. PTP will still run, but with much more jitter.

```sh
ls /dev/ptp* /dev/pps*
cat /sys/class/ptp/ptp0/clock_name
cat /sys/class/ptp/ptp0/n_pins /sys/class/ptp/ptp0/n_external_timestamps /sys/class/ptp/ptp0/n_periodic_outputs
```

`n_external_timestamps` > 0 means the PHC can timestamp external events on a pin, which is what you need for ts2phc with a PPS input.

## Step 2a: PPS into a GPIO (simple, decent)

If your SoC has no suitable PHC pin, wire the GNSS PPS to a GPIO and use the `pps-gpio` driver. The device tree binding is minimal:

```dts
pps {
    compatible = "pps-gpio";
    gpios = <&gpio1 26 GPIO_ACTIVE_HIGH>;
    /* assert-falling-edge;  add if your receiver's pulse asserts on the falling edge */
};
```

The GPIO controller and pin are board-specific. Check the PPS signal level against the SoC's IO voltage before wiring it.

Test with `ppstest` from pps-tools:

```sh
ppstest /dev/pps0
```

You should see one `assert` timestamp per second with a steadily increasing sequence number. Then let chrony discipline the system clock from PPS plus a coarse time source (NMEA through gpsd, or NTP):

```
# /etc/chrony/chrony.conf (example)
refclock SHM 0 refid NMEA noselect
refclock PPS /dev/pps0 lock NMEA refid PPS
```

GPIO PPS accuracy is limited by interrupt latency, so it's good for keeping the system clock tight, but it's not a hardware timestamp.

## Step 2b: PPS into a PHC pin (better)

If the NIC's PHC has an external timestamp input, wire PPS there and use `ts2phc`:

```sh
# generic 1-PPS with no time-of-day, discipline the PHC behind eth0
ts2phc -s generic -c eth0 -m
```

or with NMEA time-of-day from the same GNSS receiver:

```
# ts2phc.conf (example)
[global]
ts2phc.nmea_serialport  /dev/ttyS1
ts2phc.nmea_baudrate    9600
[eth0]
ts2phc.extts_polarity   rising
ts2phc.pin_index        0
```

```sh
ts2phc -f ts2phc.conf -s nmea -m
```

The `pin_index`, `channel` and polarity settings depend on your PHC. The ts2phc man page documents each option. Then bring the system clock along:

```sh
phc2sys -s eth0 -c CLOCK_REALTIME -O 0 -m
```

(The `-O` offset depends on whether your PHC carries TAI or UTC. Read the phc2sys man page's examples before copying a value.)

## Step 3: share time across machines with PTP

When the camera is on one computer and the IMU on another, run `ptp4l` on each over a network path with hardware timestamping:

```sh
ptp4l -i eth0 -m                 # client: syncs eth0's PHC to the grandmaster
phc2sys -a -r -m                 # follow ptp4l's state, sync system clock from the PHC
```

Use a switch that's PTP-aware (boundary or transparent clock) if you need the best accuracy, because an ordinary switch adds variable queueing delay.

## Step 4: stamp the sensors in hardware, not in userspace

A disciplined clock only helps if samples are stamped against it close to the event:

- **Cameras**: prefer a hardware trigger input (you choose exposure start), or a strobe/sync output you can timestamp. If the trigger or strobe goes into a PHC external-timestamp pin or a timer capture input, you get the exposure time in a clock domain you control. V4L2 buffer timestamps are usually taken by the driver at a defined point (often start or end of frame), and the `V4L2_BUF_FLAG_TSTAMP_SRC_*` flags tell you which. Check what your driver reports.
- **IMUs**: many IMUs have a data-ready interrupt and some accept an external sync input. Timestamp the data-ready interrupt in the kernel (IIO drivers do this), or feed a sync pulse so the IMU aligns its sample counter to your clock.
- **MCU front-ends**: if an MCU collects the sensors, have it capture PPS on a timer input and stamp samples with its timer, then convert to the shared timebase on the Linux side.

## Verify, don't assume

- `ptp4l` / `phc2sys` / `ts2phc` print offsets and frequency adjustments with `-m`. Watch them settle and stay settled under load.
- Physically verify: output a PHC periodic signal (if supported) or a GPIO toggle at a known time on each device, and compare edges on a scope or logic analyzer.
- Check sensor-side alignment with a shared physical event, such as an LED flash visible to the camera at a time logged by the same clock.

## Checklist

- [ ] `ethtool -T`: hardware timestamping and PHC present?
- [ ] PPS source and level-compatible wiring (GPIO or PHC pin)
- [ ] `ppstest` or `ts2phc -m` showing a stable lock
- [ ] System clock disciplined (`phc2sys` or chrony)
- [ ] Multi-host: `ptp4l` with hardware timestamps, PTP-aware switch if needed
- [ ] Sensors stamped at trigger/strobe/data-ready, not on userspace read
- [ ] Physical verification with a scope or shared event

## References

- Linux PPS documentation: https://docs.kernel.org/driver-api/pps.html
- pps-gpio device tree binding: https://www.kernel.org/doc/Documentation/devicetree/bindings/pps/pps-gpio.yaml
- Linux PTP hardware clock infrastructure: https://docs.kernel.org/driver-api/ptp.html
- PTP sysfs ABI: https://www.kernel.org/doc/Documentation/ABI/testing/sysfs-ptp
- Linux timestamping (SO_TIMESTAMPING): https://docs.kernel.org/networking/timestamping.html
- linuxptp: https://linuxptp.nwtime.org/ and man pages for ptp4l, phc2sys, ts2phc: https://linuxptp.nwtime.org/documentation/
- chrony refclock configuration: https://chrony-project.org/doc/4.6/chrony.conf.html
- V4L2 buffer flags: https://docs.kernel.org/userspace-api/media/v4l/buffer.html
