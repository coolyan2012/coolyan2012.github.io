---
layout: post
title: "Where a $299 Open-Source Robot Arm Actually Comes From: Tracing the SO-101 BOM to Shenzhen"
date: 2026-12-23 12:30:00 +0800
tags: [robotics, so-101, lerobot, supply-chain, shenzhen, hardware, bom]
description: "Line-by-line audit of the SO-101 two-arm BOM from TheRobotStudio/SO-ARM100 traced to official vendor addresses in Shenzhen and Dongguan—and why 12 servos drive 65–87% of the DIY parts bill."
image: /assets/2026-12-23-so101-shenzhen-bom/cover_4x5.png
---

*PlayYan Robotics Lab, compiled from public sources. There is no physical SO-101 on the PlayYan bench, and nothing below reflects a factory visit, teardown, or hands-on purchase. Every price, spec, and address comes from the official upstream README and vendor pages checked on 2026-12-23.*

![Schematic diagram tracing the SO-101 two-arm BOM to official vendor addresses in Shenzhen and Dongguan](/assets/2026-12-23-so101-shenzhen-bom/cover_4x5.png)

## Open-source robotics sounds distributed until you read the BOM

The SO-101 arm (designed by TheRobotStudio with Hugging Face for LeRobot) is often described as a printable desktop robot you can make anywhere. Technically that's true: the STL files are public, any FDM printer running PLA+ with a 0.4 mm nozzle and 15% infill can produce the frame, and the control stack is Apache-licensed Python.

In practice, once you add up the official two-arm (leader + follower) bill of materials in [`TheRobotStudio/SO-ARM100`](https://github.com/TheRobotStudio/SO-ARM100), open hardware stops looking distributed very quickly. Almost the entire cost sits inside one actuator SKU family, and every major node in the official parts and kit list traces back to three districts of Shenzhen plus one neighboring town in Dongguan.

## 1. Twelve servos own 65% to 87% of the DIY parts bill

Here is the exact two-arm DIY parts breakdown from the upstream README's sourcing table, checked line by line (shipping, taxes, filament, and cameras are excluded from the README table):

| Region | 12× STS3215 Servos | 2× Motor Control Boards | Cables, PSUs, Clamps, Tools | Line-Item Sum | README Printed Total | Servo Share of Sum |
|---|---:|---:|---:|---:|---:|---:|
| **US** | $166.68 ($13.89 ea) | $21.20 ($10.60 ea) | $42.00 | **$229.88** | $229.88 | **72.5%** |
| **EU** | €146.40 (€12.20 ea) | €22.80 (€11.40 ea) | €57.10 | **€226.30** | €226.30 | **64.7%** |
| **CN (Taobao/Tmall)** | ¥1,172.64 (¥97.72 ea) | ¥54.00 (¥27.00 ea) | ¥128.12 | **¥1,354.76** | ¥1,343.16* | **86.6%** |
| **JP (Akizuki)** | ¥35,760 (¥2,980 ea) | ¥1,960 (¥980 ea) | ¥7,298 | **¥45,018** | ¥44,530* | **79.4%** |

**Upstream discrepancy note: summing the individual RMB and JPY cells in the README table yields ¥1,354.76 and ¥45,018, slightly above the README's printed totals of ¥1,343.16 (+¥11.60) and ¥44,530 (+¥488). Percentages above use the line-item sums.*

Two practical observations jump straight out of that table:

- **Printing your own frame doesn't save you from the motor bill.** On the US DIY list, 12 serial bus servos already consume **$166.68 of $229.88**. On Taobao, where generic cables, power supplies, clamps, and screwdrivers are commodities, the servos climb to **86.6%** of the parts total.
- **Small electronics carry the sharpest regional markup.** Look at the Waveshare Bus Servo Adapter (A): on Tmall it is listed at **¥27** each, while the US Amazon link is **$10.60** and the EU Amazon link is **€11.40**. Retail platform fees, import freight, and warranty fulfillment absorb far more of a $4–$10 board than they do of a bulky servo bundle.

Also worth double-checking before ordering: the upstream two-arm table lists **7.4 V** STS3215 servos across both arms (7× 1/345 gear ratio C001, 2× 1/191 C044, 3× 1/147 C046). The README's own note points out you can upgrade the follower arm to the **12 V, 30 kg·cm** version—provided you also swap the 5 V supply for a **12 V 5 A+** supply. The leader arm always stays 7.4 V.

## 2. Tracing each layer to official vendor addresses

Every link below comes directly from the manufacturer's or vendor's own public contact/legal page—no guesses, no third-party directories:

1. **Actuators — Feetech RC Model Co., Ltd. (Longgang, Shenzhen)**  
   The STS3215 serial bus servo maker lists its factory address on [feetechrc.com/en/contact](https://www.feetechrc.com/en/contact) as *2 Floor, No. 60, Puxia Road, Liuyue, Henggang Town, Longgang, Shenzhen, China*. Whether you buy loose motors on Alibaba, Taobao, or Akizuki Denshi, this is the single source behind the SO-101's torque, gear ratios, and magnetic encoder behavior.

2. **Motor driver board — Waveshare Limited (Futian, Shenzhen)**  
   The driver board linked in the BOM is the [Bus Servo Adapter (A)](https://www.waveshare.com/wiki/Bus_Servo_Adapter_(A)): 9–12.6 V input, UART and USB control, theoretically driving up to 253 serial bus servos with angle, load, voltage, and mode feedback. Waveshare's official [contact page](https://www.waveshare.com/contact_us) lists *2F, World Trade Plaza south side, Fuhong Rd, Futian District, Shenzhen, China, 518039*.

3. **Global kit supplier — Seeed Technology Co., Ltd. (Nanshan, Shenzhen)**  
   Listed first among the major international 3D-printed kit suppliers in the SO-ARM100 README, Seeed Technology operates from Shenzhen. Its official SenseCAP legal entity disclosure ([sensecap.io/company-information](https://www.sensecap.io/company-information/)) names *SEEED TECHNOLOGY CO., LTD. (深圳矽递科技股份有限公司)*, established 2009, with registered address *Room 901, Building G3, TCL International E City, Shuguang Community, Xili Subdistrict, Nanshan District, Shenzhen, Guangdong, China*.

4. **Kit assembly and fulfillment — WowRobo Robotics (Qingxi, Dongguan)**  
   Listed in the README as an assembled-kit vendor for both international and China buyers, [wowrobo.com](https://www.wowrobo.com/) places its manufacturing base just across the northern border of Shenzhen: *"Near Shenzhen, China — 2/F, Building 4, Futong Industrial Park, Qingzhang Road, Qingxi Town, Dongguan City, China."*

That is the real geography behind "open-source hardware." The CAD and Python live on GitHub and Hugging Face, which makes collaboration global. The physical supply chain lives in one contiguous manufacturing belt where motors, adapter boards, enclosures, cables, and fulfillment sit within easy trucking distance of each other.

## 3. Why assembled kits barely cost more than DIY bundles

If you compare live retail prices on the two vendor product pages checked on 2026-12-23, something counterintuitive shows up immediately:

### WowRobo SO-ARM101 variants ([product page](https://shop.wowrobo.com/products/so-arm101-diy-kit-assembled-version-1))
- **Package 1** (Printed parts + 12 servos only): **$199.00**
- **Package 2** (Unassembled kit: 1 leader + 1 follower + 1 camera): **$259.00**
- **Package 3** (Fully assembled: 1 leader + 1 follower + 1 camera): **$299.00**

The delta between building both arms yourself and receiving them assembled is **$40**.

### Seeed Studio SO-ARM101 comparison table ([product page](https://www.seeedstudio.com/SO-101-Assembled-Kit-Pro-p-6691.html))
- **SO-ARM101 Pro Servo Motor Kit** (frame self-printed, no camera): **$249.90**
- **SO-ARM101 Pro Unassembled Bundle** (parts included, no camera): **$297.31**
- **SO-ARM101 Assembled Kit** (pre-assembled, USB camera included): **$299.00**

On Seeed's comparison table, the gap between the unassembled bundle and the assembled kit is **$1.69**—and the assembled version includes a USB camera. Notice one spec detail before assuming apples-to-apples with the upstream BOM: Seeed's table specifies **12 V** follower servos (with a DC 12 V 2 A supply) alongside **7.4 V** leader servos (DC 5 V 3 A), 500 g payload, and 12-bit magnetic encoders.

## What this means if you're choosing a kit or designing your own arm

1. **Don't self-source just to save $30.** Unless you already own spare STS3215 servos, enjoy wiring, or need custom 3D-printed links (like the raised leader base or overhead camera mounts in the repo's `Optional/` folder), assembling a kit from scratch saves very little over buying it pre-built once you factor in shipping, mismatched power supplies, and your own debugging time.
2. **Treat servo supply as your real single-point dependency.** Whether you build an SO-101 for research or fork it into a derivative robot, your BOM economics and spare-parts lead time are tied directly to one motor family and its exact gear ratios (1/345, 1/191, 1/147). Double-check voltage (7.4 V vs 12 V) and SKU before ordering replacements.
3. **Budget for integration, not just parts.** A $299 assembled kit gets you bolted-together hardware. Getting clean USB serial enumeration, matching motor IDs, consistent power rails, and repeatable calibration across both arms is still on you.

---

*Already have an SO-100 or SO-101 on your desk that won't calibrate or talk reliably over serial? I maintain [`so101-doctor`](https://github.com/coolyan2012/so101-doctor), a free Apache-2.0 diagnostic script that outputs a structured JSON report. If the report isn't enough to unblock your setup, the README lists optional paid troubleshooting (written report review from $75 or a 45-minute remote session from $180; no guarantees on training outcomes) via `coolyan2012@gmail.com` or `@coolyan2012` on X.*

*Sources: [TheRobotStudio/SO-ARM100](https://github.com/TheRobotStudio/SO-ARM100) · [Feetech Contact](https://www.feetechrc.com/en/contact) · [Waveshare Contact](https://www.waveshare.com/contact_us) · [Waveshare Bus Servo Adapter (A) Wiki](https://www.waveshare.com/wiki/Bus_Servo_Adapter_(A)) · [Seeed / SenseCAP Legal Info](https://www.sensecap.io/company-information/) · [Seeed SO-ARM101 Product Page](https://www.seeedstudio.com/SO-101-Assembled-Kit-Pro-p-6691.html) · [WowRobo Homepage](https://www.wowrobo.com/) · [WowRobo SO-ARM101 Product Page](https://shop.wowrobo.com/products/so-arm101-diy-kit-assembled-version-1).*
