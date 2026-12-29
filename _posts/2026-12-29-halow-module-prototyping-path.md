---
layout: post
title: "Wi-Fi HaLow Prototyping with RK3588 and Linux: From Module Choice to a 10–50 Unit Pilot"
date: 2026-12-29 16:59:00 +0800
tags: [wifi-halow, 802.11ah, rk3588, openwrt, linux, wireless, prototyping, jlcpcb, hardware]
description: "How to select a Wi-Fi HaLow module, check regional radio limits and Linux driver support, and plan a small pilot run with a carrier board and printed enclosure."
image: /assets/2026-12-29-halow-module-prototyping-path/card1.jpg
---

*Compiled from public manufacturer and regulatory documentation. This is engineering guidance, not a bench test. The images are synthetic concept visuals, not photos of real hardware.*

![AI concept visual of a generic HaLow module, carrier board and antenna on an ESD workbench](/assets/2026-12-29-halow-module-prototyping-path/card1.jpg)

*AI concept visual (3D render).*

A field robot may need to send position, battery state and fault messages from places where ordinary 2.4 GHz Wi-Fi struggles. Wi-Fi HaLow, based on IEEE 802.11ah, is one way to carry that IP traffic over a sub-GHz link. Before choosing a module, decide where the device will be used and how much data it must send. Those two decisions determine the channel width, the useful throughput and sometimes the exact module variant.

## Where HaLow fits

The [Wi-Fi Alliance overview](https://www.wi-fi.org/system/files/Wi-Fi_CERTIFIED_HaLow_Technology_Overview_20211102.pdf) describes HaLow as a sub-1 GHz technology with longer reach and better penetration than conventional Wi-Fi. Lower frequencies and narrower channels improve the link budget. The trade-off is data rate: at the edge of coverage, Wi-Fi Alliance describes operation at 150 kbps in MCS 10 mode. Native IP support means a field device can use familiar network protocols instead of a separate application gateway translating every sensor message.

For a robot, a sensible split is to process camera data locally or send high-rate data over conventional Wi-Fi, Ethernet or another higher-capacity link, while HaLow carries telemetry, supervisory commands and occasional snapshots. Morse Micro's [European application note](https://docs.morsemicro.com/application-notes/appnote-61-wi-fi-halow-in-europe) says that HaLow under the EU rules it describes is unsuitable for continuous HD video or broadband extension. Whatever radio carries normal traffic, a robot's emergency stop should remain a local safety function that works when the wireless link disappears.

## Choose the region before the module

A chip may tune across a wide frequency range while a particular module is built and approved for only part of it. Morse Micro's [MM6108 datasheet](https://docs.morsemicro.com/datasheets/mm6108-datasheet) gives 850–950 MHz for the chip. Its [MM6108-MF08651-US module](https://docs.morsemicro.com/datasheets/mm6108-mf08651-us-datasheet) is specified for 902–928 MHz.

| Market | Band and main limits |
| --- | --- |
| United States | 902–928 MHz. Under [47 CFR 15.247](https://www.law.cornell.edu/cfr/text/47/15.247), digitally modulated systems are limited to 1 W conducted output power with antennas up to 6 dBi. Above 6 dBi, output power generally has to be reduced by the excess gain. Digital systems also need a minimum 6 dB bandwidth of 500 kHz. |
| European Union | 863–868 MHz wideband data transmission devices: 25 mW e.r.p., bandwidth above 600 kHz and up to 1 MHz, duty cycle up to 10% for network access points and 2.8% otherwise. These are harmonized conditions in [Commission Implementing Decision (EU) 2019/1345](https://eur-lex.europa.eu/legal-content/EN/TXT/?uri=CELEX%3A32019D1345), band 84. |
| Japan | Around 920 MHz. For active telemetry and data transmission, Japan's [Ministry of Internal Affairs and Communications](https://www.tele.soumu.go.jp/j/adm/system/ml/920mhz/index.htm) lists licence-free carrier-sense devices at 920.5–928.1 MHz with up to 20 mW antenna power. A separate 250 mW category at 920.5–923.5 MHz requires licensing or registration. Both have transmission-time and pause requirements. |
| Australia and New Zealand | Wi-Fi Alliance lists 915–928 MHz. Check each country's current power and access conditions before ordering a regional variant. |

These are regulatory categories, not a guarantee that every module may transmit at the maximum. The EU limits explain much of the difference between regions. Morse Micro says its European devices use 1 MHz channels there, and that a second harmonized band, 916.4–919.4 MHz, varies by member state and is not part of its default EU configuration.

The difference is visible in commercial hardware. ALFA's [AHUA8108 USB adapter](https://www.alfa.com.tw/products/ahua8108), built on the newer Morse Micro MM8108, lists 1/2/4/8 MHz channels for its US version, 1 MHz for the EU version and 1/2/4 MHz for Japan. Build a separate configuration and label for each regional version, and make sure neither the user nor a generic firmware update can silently switch a unit to the wrong region.

## MM6108, NRC7292, NRC7394 and the host interface

**Morse Micro MM6108.** The chip supports 1, 2, 4 and 8 MHz channels and up to 32.5 Mbps PHY rate using an 8 MHz channel. Its host interfaces are SDIO 2.0, in 1-bit or 4-bit mode, and SPI. It needs a 3.0–3.6 V supply. Modules add the RF front end: the US module above includes a power amplifier, low-noise amplifier and filtering and lists up to 24.5 dBm output.

**Newracom NRC7292 and NRC7394.** [NRC7292](https://newracom.com/products/nrc7292) supports 1/2/4 MHz channels and 150 kbps to 15 Mbps PHY rates. It can run standalone or connect to a host through SPI or UART. [NRC7394](https://newracom.com/products/nrc7394) also supports 1/2/4 MHz and up to 15 Mbps, with dedicated SPI and UART host interfaces. Newracom notes that its standalone mode has lower throughput than host mode.

Treat all of these rates as PHY figures. Protocol overhead, retransmissions, weaker signals and other devices on the same channel reduce what the application receives. Size the link for the slowest mode you still expect to use at the edge of the site, with all planned devices sharing the channel.

Morse Micro's [SDIO/SPI design guide](https://docs.morsemicro.com/application-notes/appnote-15-mm6108-sdio-spi-design-guide) describes SDIO as the more standardized and generally easier interface to debug. For SPI, the host needs full-duplex mode 0 and level-triggered interrupts; DMA matters if the bus must deliver full throughput. The guide also specifies external pull-ups on SDIO data and command lines. A USB adapter is useful for early experiments because it avoids designing a carrier first, but check its driver requirements just as carefully.

Rockchip's [RK3588 datasheet](https://www.rock-chips.com/uploads/pdf/2022.8.26/191/Rockchip%20RK3588%20Brief%20Datasheet%20V1.0_20250828.pdf) lists SDIO, SPI and USB interfaces. That does not mean every RK3588 board exposes a free one. Check the specific board's schematic, pin multiplexing and I/O voltage, and see whether the onboard Wi-Fi or storage already uses the bus. Bring reset, wake and interrupt signals out to the host as the module datasheet requires. For a small sensor gateway, a simpler Linux or OpenWrt board may be enough; use an RK3588-class host when the device also has local processing to do.

## Linux and OpenWrt support is a porting task

Morse Micro's [Linux porting guide](https://docs.morsemicro.com/application-notes/appnote-24-linux-porting-guide) lists a vendor driver, kernel patches, modified hostapd and wpa_supplicant, control utilities, chip firmware and board configuration files (BCF). It warns that modules from different manufacturers may need different BCFs, and that an incompatible set can prevent communication or sharply reduce throughput. Its reference kernels are Raspberry Pi kernels, so an RK3588 board's kernel should be treated as a separate integration target.

For OpenWrt, Morse Micro publishes [its own OpenWrt tree](https://github.com/MorseMicro/openwrt) and a [package feed](https://github.com/MorseMicro/morse-feed) to layer onto an OpenWrt build. The feed includes driver and firmware packages, with optional mesh and other features. Don't assume that a stock OpenWrt image already supports the module.

Newracom's [NRC7394 Linux package](https://github.com/newracom/nrc7394_sw_pkg) documents a Raspberry Pi 4 setup and says its bundled board data is for the NRC7394 EVK. Other modules need the board data supplied by their vendor. Newracom also says NRC7394 modules require initialization and RF calibration.

Before committing to a carrier PCB, get an access point and a client associating on the exact host board and kernel intended for the pilot. If the two ends use different chip vendors, check that combination specifically. Record the kernel commit, device-tree changes, driver, firmware, board configuration and wireless userspace versions together, and include them in the rollback image.

## Antenna and enclosure

Use an antenna specified for the regional band. A 2.4 GHz antenna is not a substitute: the free-space quarter wavelength is about 8.2 cm at 915 MHz, compared with about 3.1 cm at 2.4 GHz. Follow the module vendor's guidance for the RF trace, connector and ground plane, and keep coaxial pigtails short and mechanically secured.

Place the antenna away from batteries, motor wiring, metal brackets and other radios, then check the complete assembled device. A [Bambu Lab](https://bambulab.com/en-us) printer can produce several revisions of an enclosure for fit checks. Use a plain plastic material around an internal antenna rather than a metal- or carbon-filled one that could attenuate the signal, or mount an external antenna. Leave access for programming and serial debugging, and add strain relief where cables enter. A printed shell on its own does not establish outdoor waterproofing.

A certified module reduces the compliance work but does not finish it. The FCC's [module integration guide](https://apps.fcc.gov/kdb/GetAttachment.html?desc=996369+D04+Module+Integration+Guide+V02&id=bNCiEdkFEKnHsZF9GHCNdg%3D%3D&tracking_number=44637) says host manufacturers remain responsible for following integration instructions, using permitted antennas, meeting RF exposure conditions and addressing simultaneous transmitters and the host's digital circuitry.

## A 10–50 unit pilot in Shenzhen

Start with an evaluation kit or a pair of adapters for the destination region. Once the software and traffic requirements are settled, order an initial few carrier boards through JLCPCB before committing to the full pilot.

Look up the exact manufacturer part number and regional suffix on [LCSC](https://www.lcsc.com/) and in the JLCPCB parts library. Availability of a specific HaLow module should be confirmed at ordering time; this article does not establish stock or pricing. If complementary parts or modules are sourced in Huaqiangbei, record the supplier and lot, and check markings, packaging and regional versions against the manufacturer's documents. Ask for the calibration data and certification documents that apply to that exact part.

![Checklist for selecting HaLow hardware and preparing a pilot run](/assets/2026-12-29-halow-module-prototyping-path/card2.jpg)

*Top-right image: AI concept visual.*

JLCPCB supports [customer-supplied parts](https://jlcpcb.com/help/article/how-to-use-my-own-parts-for-pcb-assembly-order) through pre-order, global sourcing and consignment. The parts must appear in the BOM and placement files and be selected during component matching. Check the available quantity before placing the assembly order. Another practical option is to have the carrier assembled with the radio footprint left empty and attach modules later, if the module package and rework process allow it.

Before releasing the remaining units, close the enclosure on the initial samples and check link behavior in the intended environment: open path, obstacles, several devices transmitting, motor operation and reconnection after power loss. Then freeze the PCB revision, BOM, antenna, enclosure and software image.

For each unit in the 10–50 unit pilot, check supply voltage and polarity, module identification, regional configuration, association, reconnection and the device's response to loss of the link. Store a serial number with the module lot and firmware versions. If an alternate module is needed later, repeat the checks affected by the change rather than treating the same chip name as proof of compatibility.

## Sources

- [Wi-Fi Alliance: Wi-Fi CERTIFIED HaLow Technology Overview](https://www.wi-fi.org/system/files/Wi-Fi_CERTIFIED_HaLow_Technology_Overview_20211102.pdf)
- [Morse Micro: MM6108 Datasheet](https://docs.morsemicro.com/datasheets/mm6108-datasheet)
- [Morse Micro: MM6108-MF08651-US Datasheet](https://docs.morsemicro.com/datasheets/mm6108-mf08651-us-datasheet)
- [Newracom: NRC7292](https://newracom.com/products/nrc7292) and [NRC7394](https://newracom.com/products/nrc7394)
- [ALFA Network: AHUA8108](https://www.alfa.com.tw/products/ahua8108)
- [FCC: 47 CFR 15.247](https://www.law.cornell.edu/cfr/text/47/15.247)
- [EUR-Lex: Commission Implementing Decision (EU) 2019/1345](https://eur-lex.europa.eu/legal-content/EN/TXT/?uri=CELEX%3A32019D1345)
- [Japan MIC: Use of radio stations in the 920 MHz band](https://www.tele.soumu.go.jp/j/adm/system/ml/920mhz/index.htm)
- [Morse Micro: Linux Porting Guide](https://docs.morsemicro.com/application-notes/appnote-24-linux-porting-guide)
- [JLCPCB: Using your own parts for PCB assembly](https://jlcpcb.com/help/article/how-to-use-my-own-parts-for-pcb-assembly-order)
