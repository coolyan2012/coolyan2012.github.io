---
layout: post
title: "BELABOX on RK3588: Three Ways a DIY Build Breaks Before It Streams a Frame"
date: 2026-12-10
tags: [belabox, irl-streaming, rk3588, srtla, cellular, usb, radxa]
description: "A modem that kills HDMI capture, USB ports that share a small current budget, and an M.2 slot that can't see the SIM. What public docs and forum threads say about the real pitfalls of building a BELABOX on an RK3588 board. Compiled from public sources, not from a build."
image: /assets/2026-12-10-belabox/cover_4x5.png
---

*Compiled from public sources. PlayYan has not built or tested a BELABOX unit. Nothing below is a measurement or a hands-on result. It's a reading of the official BELABOX page, the BELABOX community wiki and Radxa's forum and docs, with links so you can check every claim. Details change, so confirm against the current pages before you buy parts.*

A BELABOX build can look finished and still not stream. The board boots and the modems are plugged in, but HDMI capture drops the moment a modem registers. Or the board runs fine until the fourth modem. Or the SIM is in the slot and the modem says there isn't one.

None of these are software bugs you can patch around, and the BELABOX documentation says so itself. Here is what the public record says about each one, and where the three meet in the same box.

![Concept diagram: the signal and power chain of a BELABOX on an RK3588 board, with the three failure points marked](/assets/2026-12-10-belabox/diagram.png)

## Failure 1: the modem is jamming your capture input

The official [BELABOX RK3588 page](https://belabox.net/rk3588) is blunt about this. Under known issues it says that on all supported boards, routing the HDMI cable very close to an LTE or 5G modem, or placing the board next to the modem, "can cause interference that makes the HDMI capture fail until the modem is removed."

The effect, it says, varies with the HDMI cable, the LTE bands and the modem's transmit power. Its assessment is that this "appears to be a hardware design issue" and that a software fix is "very unlikely." The page's advice is to be prepared to move your modems away from the board and the HDMI cable.

Board choice matters here, according to the same page's comparison table:

- Radxa Rock 5B+: the page says its HDMI capture appears even less affected than the Orange Pi 5 Plus, and an update note says it "appears to have solved, or at least drastically improved" the problem. That is the maintainer's wording, not a guarantee.
- Orange Pi 5 Plus: described as less affected than the Rock 5B and the Banana Pi BPI-W3, but still affected in some cases.
- Rock 5B and BPI-W3: listed with "mobile network modems cause HDMI capture to fail if placed next to the board / HDMI cable."

The page says that if this is a deal-breaker, don't build on these boards at all. That's a surprisingly honest line for a project page.

What it means for a build: the layout of the case is part of the signal chain. A compact enclosure that puts modems, antennas and the HDMI input a few centimeters apart is exactly the geometry the page warns about. The mitigation the page itself points to is distance. Anything beyond that, like shielding or cable choice, you would have to work out empirically. I found no published measurements.

## Failure 2: the USB ports are a shared, small power budget

The RK3588 page publishes how much current each board can give to USB devices, and the numbers are the part most DIY guides skip. Its footnote says this "determines what kind and how many USB modems can be connected directly, without using a powered USB hub." Per the table:

- Rock 5B+: 3.0 A on the USB-C port; 1.45 A shared between the two USB 2.0 ports and the top USB 3.0 port; 1.0 A for the bottom USB 3.0 port.
- Orange Pi 5 Plus: 1.5 A shared between the two USB 3.0 ports; 1.5 A for the USB-C port; 1.0 A shared between the two USB 2.0 ports.
- Rock 5B and BPI-W3: 1.0 A shared across the USB 2.0 pair and 1.0 A shared across the USB 3.0 pair, and the page says they "can't provide enough power for more demanding USB modems."

The page also says that in a typical setup the modems use most of the power in the whole system. That fits the community's notes. The [BELABOX tutorial wiki](https://github.com/BELABOX/tutorial/wiki/Peripherals,-accessories-and-power-banks) is a community list of what people have tried, explicitly not a curated buying guide, but it's full of power hints:

- One Huawei E8372h variant is noted as able to "draw way over 1amp in low signal areas."
- The Quectel EC25-G is noted as having power draw that "appears to peak higher than others."
- The Quectel RM520N-GL 5G modem is noted as unstable on the USB 2.0 and 3.0 ports of an Orange Pi 5 Plus with some carrier boards, but fine on the USB-C port or with a carrier board that has its own auxiliary power input. The note says it depends heavily on how much current the SBC can supply.
- In the [modem setup wiki](https://github.com/BELABOX/tutorial/wiki/Initial-setup-steps-for-various-M.2-modem-module-models), a user writes that the Dell DW5930e (Foxconn T99W175, a 5G modem that needs hardware mods to enable USB mode) "can draw a lot of power," was "*not* stable" on a Rock 5B+ 1.45 A port, and appeared stable on the onboard M.2 socket.

Two more details are easy to miss. The first is where the power comes from. The BELABOX page says a USB PD input lets the board negotiate a higher voltage and current limit, which "generally improves stability" and gives downstream modems steadier power. It also notes that on the Rock 5B, higher-voltage PD negotiation was turned off because it caused reboot looping with many power banks and supplies. The wiki's power bank list has user notes of its own: one reports that using the USB-C PD socket cut power to the other ports on that bank, and another says its USB-A port renegotiates when something is plugged into a USB-C port. Whether your power bank behaves is not something the spec sheet tells you.

The second is what a brownout looks like. It rarely looks like "low power." A general USB-engineering article from a proxy-farm vendor, [mobileproxy.space](https://mobileproxy.space/en/pages/powering-and-cooling-a-proxy-farm-usb-hubs-power-supplies-and-fighting-modem-overheating.html), describes the typical pattern: the voltage at a hub port sags under a registration current spike, the modem's regulator can't cope, the modem resets, and from the host it looks like a sudden disconnect and re-enumeration. That article is about a different product, and it is background, not BELABOX evidence. It does explain why "it works with one modem" tells you little about four.

A powered hub fixes the budget but adds its own risk, and the wiki's hub list is mostly "tested with" notes from other people's setups. Treat it as a starting list, not a guarantee.

## Failure 3: the M.2 slot cannot see the SIM

This one is the most specific, and the best documented. The RK3588 page lists, as a disadvantage of the Rock 5B+, that "a workaround is required to allow many M.2 modems to detect the SIM card," and links a photo captioned "Tape up over the pin above" showing a SIM slot with a strip of tape over one contact.

The reasoning is in a [Radxa forum thread](https://forum.radxa.com/t/rock-5b-sim-card-design-flaw/24530) from November 2024. The poster says the modems tried (a Sierra Wireless EM7455 and a Foxconn T77W968) expect the SIM detect line to behave one way, while the board's SIM slot wires its detect switch the other way, so the modems report no SIM. The poster's workaround is to tape over the detect contact. The SIM then has to be present at boot and can't be hot-swapped, and with ModemManager the modems didn't detect the SIM at all without the tape.

The thread is not one-sided. Another user with a Quectel EC25 said his SIM was detected fine, and a Radxa engineer in the thread reported getting SIM status working by turning on SIM status reports and setting the detect level to low with Quectel AT commands (`AT+QSIMSTAT=1`, `AT+QSIMDET=1,0`), without modifying the slot. So whether you hit this depends on the modem. A second [Radxa forum thread](https://forum.radxa.com/t/rock-5b-wwan-support-hardware-bug/25780) from February 2025 reports the same tape fix with an EM7455, and Radxa's own [B-key docs page](https://docs.radxa.com/en/rock5/rock5b/getting-started/interface-usage/pcie-b-key) lists the EM7430/EM7455 SIM problem under third-party accessory issues, suggesting that shielding one detection pin makes it work.

The M.2 slot has other traps in the same threads:

- A forum user, citing Radxa's schematic, says the slot is wired for USB only, so PCIe modems won't work. The BELABOX page also says the board's M.2 42 mm B-key slot won't fit full-length 52 mm modems.
- The WWAN thread reports that on Armbian, DietPi and mainline kernels in early 2025 the modem appeared and then disappeared, while Radxa's official Debian image worked. A later post in that thread reports a Collabora kernel branch working. This is a good reason to use BELABOX's own image rather than a generic distro, and a reminder that these reports are dated.
- Second-hand modems often arrive in factory test mode. The BELABOX wiki says "a lot of second-hand modules (from AliExpress et al) have FTM enabled on delivery," and lists AT commands to change it.

Taping a contact in a SIM slot is a hardware modification. It's in the maintainer's own documentation, but whether it suits your board revision and your modem is your call.

## Why these three fail together

Each pitfall is documented separately, but the box is one object. What follows is my inference from the sources, not something I have tested. The modem that radiates into the HDMI input is the same modem that draws a current peak from a shared USB rail, and may be the one you wanted in the M.2 slot, where it also needs the SIM to be seen. Moving modems away from the HDMI cable (Failure 1) probably means longer USB cables or a carrier board, which adds voltage drop and another power path to get right (Failure 2). A carrier board with its own SIM slot would avoid the Rock 5B+ slot's detect-pin issue (Failure 3), but the wiki shows carrier boards differ in how they regulate and supply power.

The wiki also lists USB carrier boards for M.2 modems with notes on their regulators and power inputs. That is useful, and it is exactly the kind of choice where a wrong guess costs a weekend.

One more practical point from the wiki: connect at least the recommended antennas to a modem before powering it, or you risk damaging the modem's antenna amplifier.

## What this is, and what it isn't

This article is a reading of public documentation. It's not a test report. The BELABOX project says it spent several months of full-time work evaluating boards and fixing drivers after the first proof of concept, which tells you where the effort goes.

## If you'd rather not do the debugging yourself

PlayYan offers paid remote consulting on wireless and embedded Linux, and BELABOX RK3588 setup help is one of the scopes: reviewing your parts list, reading logs, working through modem detection and power layout with you. It's advisory and remote. PlayYan hasn't built a BELABOX unit, there are no past BELABOX clients to point to, and no result is promised. The goal is a second pair of eyes on exactly the failure points above. Scope and price are agreed with you before any work starts.

To ask, email **coolyan2012@gmail.com** or DM **@coolyan2012** on X.

## References

All pages below were opened on 2026-12-10.

- BELABOX for Rockchip RK3588 (boards, USB power table, known issues, FAQ): https://belabox.net/rk3588
- SIM workaround photo on the RK3588 page: https://belabox.net/img/rock-5b-plus-sim-workaround.jpeg
- BELABOX tutorial wiki, Peripherals, accessories and power banks: https://github.com/BELABOX/tutorial/wiki/Peripherals,-accessories-and-power-banks
- BELABOX tutorial wiki, Initial setup steps for various M.2 modem modules: https://github.com/BELABOX/tutorial/wiki/Initial-setup-steps-for-various-M.2-modem-module-models
- Radxa forum, "Rock 5B+ SIM card design flaw": https://forum.radxa.com/t/rock-5b-sim-card-design-flaw/24530
- Radxa forum, "Rock 5B+ WWAN Support [Hardware bug]": https://forum.radxa.com/t/rock-5b-wwan-support-hardware-bug/25780
- Radxa docs, PCIe B Key (only for ROCK 5B+): https://docs.radxa.com/en/rock5/rock5b/getting-started/interface-usage/pcie-b-key
- mobileproxy.space, USB hub power and voltage drop (general background): https://mobileproxy.space/en/pages/powering-and-cooling-a-proxy-farm-usb-hubs-power-supplies-and-fighting-modem-overheating.html

*The diagram and cover are concept graphics drawn from the sources above. They are not photos of a real device and show no test results.*
