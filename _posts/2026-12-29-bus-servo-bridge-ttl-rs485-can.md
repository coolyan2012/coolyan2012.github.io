---
layout: post
title: "The Small Board Between Your SBC and Your Bus Servos: TTL vs RS485 vs CAN"
date: 2026-12-29 13:00:00 +0800
tags: [robotics, bus-servos, feetech, sts3215, so-101, rs485, can, prototyping, jlcpcb, hardware]
description: "How to choose between TTL, RS485 and CAN bus-servo adapters, wire the power and data paths, and prepare a 10–50 unit pilot run of the adapter board."
image: /assets/2026-12-29-bus-servo-bridge-ttl-rs485-can/card1.png
---

*Compiled from public manufacturer and LeRobot documentation. This is engineering guidance, not a bench test. The images are synthetic concept visuals, not photos of real hardware.*

![AI concept visual: TTL bus, RS485 and CAN comparison above a rendered workbench with adapter boards and daisy-chained servos](/assets/2026-12-29-bus-servo-bridge-ttl-rs485-can/card1.png)

*AI concept visual (3D render).*

Between a single-board computer and a chain of robot servos there is usually a small adapter board. It carries commands to the servos and often distributes their separate power supply. Choosing that board starts with the actuator: changing the adapter alone will not turn a TTL servo into an RS485 or CAN servo.

## Three buses, three different jobs

**TTL bus.** A LeRobot SO-101 arm connects its controller to a daisy chain of servos with 3-pin cables. Feetech's STS3215 is a half-duplex serial servo; the [ST-3215-C001 page](https://ftservo.github.io/ftservo-wiki/en/products/models/st-3215-c001/main/) lists IDs 0–253 and speeds from 38.4 kbps to 1 Mbps. The cable carries one signal wire, power and ground. This is a sensible starting point for a desktop arm with short cable runs. Feetech itself points builders toward its RS485 SMS family for very long cables or electrically noisy sites.

**RS485.** Here the signal is the voltage difference between two wires, A and B. Feetech's common RS485 harness has four wires: A, B, supply and ground. Feetech recommends RS485 for larger robots and longer wiring. The [Feetech interface guide](https://ftservo.github.io/ftservo-wiki/en/getting-started/) also notes that most SM-series models use SMS, while some use Modbus-RTU, so check the protocol as well as the connector.

**CAN and CAN-FD.** CAN is also a differential bus, but it defines how nodes arbitrate access and detect errors. It suits a mobile robot with several joint motors, wheels and other controllers sharing a backbone. For CAN-FD, first confirm actuator support: [CubeMars documents both CAN and CAN-FD](https://www.cubemars.com/data/cms/202612/ak-series-motor-module-v4-driver-software-user-manual.pdf) for the driver covered by its AK-series V4 manual. Match the adapter to the motor's documented protocol and bit rates.

A mobile robot can also mix buses: keep a local TTL arm or gripper and use RS485 or CAN for the longer backbone.

## Keep motor power away from the logic supply

Feetech's [power and wiring guide](https://ftservo.github.io/ftservo-wiki/en/getting-started/wiring/) is explicit: USB communication must not power the servo motors. Motor power comes from an external supply, and the grounds are shared for a non-isolated adapter. For isolated adapters, follow the adapter's grounding instructions.

Check the full model suffix. LeRobot's [SO-101 assembly instructions](https://huggingface.co/docs/lerobot/main/en/assemble_so101) specify 5 V for the 7.4 V STS3215 motors and 12 V for the 12 V version, and warn that the wrong supply can damage the motors. Size the supply for the servos that move at the same time.

Feetech suggests grouped power supplies and decoupling near the bus. For a custom board, add the following checks:

- Put bulk capacitance near the servo power input, with a voltage and ripple rating suited to the supply, and check inrush when power is applied.
- Add reverse-polarity protection and a fuse or electronic current limiter. Size it to protect the wiring and connectors while tolerating normal starting current.
- Give the actuator power rail a hardware emergency stop. Decide what happens mechanically when power is removed, because a lifted arm may drop.

## Direction switching and ID collisions

The host UART has separate TX and RX lines; a TTL bus servo has one shared data wire. Feetech shows one conversion circuit using 74LVC1G126 and 74LVC1G125 buffers with an interlocked direction signal. Its RS485 example uses a transceiver whose direction is also controlled by a transmit-enable signal.

On a custom board, release the bus only after the last stop bit has physically left the UART, and do it before the servo starts replying. Check return-delay settings and possible transmit echoes.

Duplicate IDs cause another kind of collision. LeRobot notes that new motors usually have a default ID of 1, and its [SO-101 setup procedure](https://huggingface.co/docs/lerobot/so101) connects motors one at a time to assign unique IDs and matching baud rates. Don't send a broadcast ID change while several servos are attached. Label each configured servo and record its ID. CAN nodes likewise need unique node IDs.

Also check jumpers and UART labeling for the exact board. [Waveshare's Bus Servo Adapter (A)](https://www.waveshare.com/wiki/Bus_Servo_Adapter_%28A%29) specifies RX-to-RX and TX-to-TX wiring, whereas [Seeed's Bus Servo Driver Board](https://wiki.seeedstudio.com/bus_servo_driver_board/) documents crossed TX/RX connections. 

## Cables and termination

Feetech lists several TTL connector families, including two different 2.0 mm families that must not be interchanged. Match the connector part number and pinout.

Keep daisy chains short, leave slack at joints, and avoid star branches. The first cable in a chain carries current for every downstream servo unless additional power is injected. Check voltage drop at the last servo, and size the wiring and connectors for the current nearest the supply. For RS485 and CAN, use a twisted pair for the differential signals.

CAN needs a 120 ohm terminator at each of the two physical ends. RS485 termination depends on cable length and signal speed; TI recommends providing termination that can be enabled by jumpers and enabling it only at the ends. Count any termination already built into the adapter or actuator.

## A 10–50 unit pilot run

![AI concept visual: pilot checklist with a rendered adapter board in a 3D-printed enclosure and connected servos](/assets/2026-12-29-bus-servo-bridge-ttl-rs485-can/card2.png)

*AI concept visual (3D render).*

Start with a few off-the-shelf adapters to confirm the interface and software. Design a custom board if the pilot needs integrated protection, different connectors or specific mounting.

Build the BOM with manufacturer part numbers and [LCSC](https://www.lcsc.com/) part numbers: USB-to-UART bridge or direct UART interface, buffers or transceivers, protection parts and connectors. Approve alternate parts before ordering. For JLCPCB assembly, prepare the BOM and component placement file, and confirm which connectors are assembled; [JLCPCB supports mixed surface-mount and through-hole assembly](https://www.jlcpcb.com/capabilities/pcb-assembly-capabilities). Inspect a small first batch before releasing the rest of the pilot.

Print a Bambu Lab enclosure around the actual board and plugs, with cable strain relief and access to the ports. Give every pilot unit the same end-of-line checks: polarity and voltage with no servos, communication with each assigned ID, termination state, and the emergency-stop response.

## Sources

- [LeRobot: SO-101](https://huggingface.co/docs/lerobot/so101)
- [LeRobot: Assemble SO-101](https://huggingface.co/docs/lerobot/main/en/assemble_so101)
- [Feetech: ST-3215-C001](https://ftservo.github.io/ftservo-wiki/en/products/models/st-3215-c001/main/)
- [Feetech: Get started and common servo interfaces](https://ftservo.github.io/ftservo-wiki/en/getting-started/)
- [Feetech: Power and wiring](https://ftservo.github.io/ftservo-wiki/en/getting-started/wiring/)
- [Feetech: Families and interfaces](https://ftservo.github.io/ftservo-wiki/en/products/series/)
- [Waveshare: Bus Servo Adapter (A)](https://www.waveshare.com/wiki/Bus_Servo_Adapter_%28A%29)
- [Seeed Studio: Bus Servo Driver Board](https://wiki.seeedstudio.com/bus_servo_driver_board/)
- [Texas Instruments: Introduction to the Controller Area Network](https://www.ti.com/lit/an/sloa101b/sloa101b.pdf)
- [Texas Instruments: Ten Ways to Bulletproof RS-485 Interfaces](https://www.ti.com/lit/an/snla049b/snla049b.pdf)
- [CubeMars: AK-series V4 driver software manual](https://www.cubemars.com/data/cms/202612/ak-series-motor-module-v4-driver-software-user-manual.pdf)
- [JLCPCB: PCB assembly capabilities](https://jlcpcb.com/capabilities/pcb-assembly-capabilities)
- [LCSC](https://www.lcsc.com/)

*Visual and testing note: both images are AI concept visuals, created as 3D renders of generic hardware for this post. This article is based on public documentation and does not report a bench test.*
