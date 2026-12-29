---
layout: post
title: "From One 3D Print to 50 Units: Choosing an Enclosure Process for a Hardware Pilot Run in Shenzhen"
date: 2026-12-29 21:00:00 +0800
tags: [enclosures, 3d-printing, vacuum-casting, cnc, injection-molding, prototyping, shenzhen, wireless, hardware]
description: "How to move a hardware enclosure from a single FDM print to a 10–50 unit pilot run, and how to decide when injection-mould tooling is justified."
image: /assets/2026-12-29-enclosure-path-pilot-run/card1.jpg
---

*Compiled from public manufacturer documentation. This is engineering guidance, not a bench test. The images are synthetic 3D concept visuals, not photos of real hardware.*

![AI concept visual of printed enclosure halves, a PCB, calipers and painted shell samples](/assets/2026-12-29-enclosure-path-pilot-run/card1.jpg)

*AI concept visual (3D render).*

An enclosure that fits one prototype can still be awkward to assemble fifty times. Screws may strip, painted cut-outs may become tight, or an insert may sit too close to the antenna. For a pilot run in Shenzhen, choose the enclosure process according to what the next batch needs to prove.

## Start with a fit check

The first enclosure can be an FDM print from a desktop machine such as a [Bambu Lab](https://bambulab.com/en-us) printer. Use it to check PCB fit, component heights, connector access, battery space and screw access. The same printer can make assembly jigs, drilling guides and fixtures that hold a unit during testing. FDM layer lines usually make these parts less suitable as appearance samples without extra finishing.

[JLC3DP](https://jlc3dp.com/capabilities/3d-printing-service) lists SLA resin printing, which produces smooth, detailed parts, alongside MJF and SLS for nylon parts. SLA is a good choice for an appearance model or a casting master. MJF or SLS nylon suits functional housings, brackets and snap fits. Printing remains convenient while the PCB is still changing, since no mould is needed.

## Make the pilot batch

For 10–50 units, a single housing can combine several processes. [JLCCNC](https://jlccnc.com/capabilities/cnc-machining-service) lists aluminium 6061 and 7075 as well as POM. Aluminium is useful when the enclosure or a base plate needs to spread heat or provide stiffness. POM is a stiff, low-friction, dimensionally stable plastic for guides and sliders.

Vacuum casting can make pilot parts that look closer to moulded ones. [JLC3DP's urethane casting service](https://jlc3dp.com/services/urethane-casting) starts with a finished 3D-printed master, makes a silicone mould around it and casts polyurethane resin. Rigid, flexible and transparent resins are available. Silicone moulds have a limited life; ask how many usable parts the supplier will commit to per mould. A two-piece enclosure also needs a mould for each half.

When sourcing in Shenzhen or through online services, send every supplier the same revision-controlled package: a 3D model, a drawing with the critical dimensions, material, colour and finish. Ask for a small first-article batch before releasing the rest. Compare the cost of a finished enclosure, including inserts, painting and marking.

## Finish to one reference sample

JLC3DP lists sanding and spray painting among its finishing options, and its guidance for painting resin calls for sanding followed by primer. A typical cosmetic sequence is sanding, primer, spray paint, then markings by silk-screen or pad printing. Pad printing is useful for markings on curved surfaces. Aluminium can instead be bead-blasted and anodised.

Mark cosmetic surfaces and areas to mask on the drawing. Mask threads, sealing surfaces, grounding points and tight mating features, and allow for coating buildup elsewhere. Keep one approved part as the colour and texture reference.

![Pilot-run enclosure DFM checklist with an AI concept visual](/assets/2026-12-29-enclosure-path-pilot-run/card2.jpg)

*AI concept visual (3D render).*

## Design details that carry into production

Keep walls reasonably uniform and use ribs where the part needs stiffness. [Protolabs' moulding guidance](https://www.protolabs.com/resources/design-tips/improving-part-design-with-uniform-wall-thickness/) explains that uneven walls can cause sink marks and warping. If the part is likely to be moulded, add draft to vertical faces early.

Printed threads or self-tapping screws are adequate for a quick fit check. For repeated servicing, use metal inserts. [Formlabs](https://formlabs.com/blog/adding-screw-threads-3d-printed-parts/) describes heat-set inserts for thermoplastics and glued inserts for SLA resin, which does not soften in the same way. Take the hole diameter and depth from the insert datasheet, and leave enough plastic around the boss.

For PCB mounting bosses, keep the supporting tops at the same height and use one locating pin with a second point that allows some movement, such as a slot, so the board is not over-constrained. Leave clearance around the PCB edge and enough room in connector openings for the plug. JLC3DP publishes different typical tolerances for SLA and for MJF or SLS, so recheck critical fits when changing processes.

If the device is wireless, reserve a plain plastic window over an internal antenna. Keep metal, screws, brass inserts and batteries out of that area, and avoid metallic or conductive coatings there. Aluminium housings can use a separate plastic window or an external antenna. Espressif's [ESP32-S3 layout guidance](https://docs.espressif.com/projects/esp-hardware-design-guidelines/en/latest/esp32s3/pcb-layout-design.html) recommends clearance around the module's PCB antenna inside the housing and testing the final product. Check the radio again with the finished enclosure closed.

## When to pay for injection tooling

Consider injection moulding when the PCB, enclosure and connectors are frozen and there are enough expected orders to recover the tooling cost. Five hundred units is a reasonable point to request quotes, not a universal threshold. A simple part or a firm order book can justify tooling earlier; a product that is still changing may stay with printing or casting for longer.

The break-even quantity is the tooling cost divided by the saving in finished-part cost compared with the tool-free process. Include expected tool modifications, minimum order quantities and the risk of leftover stock after a design change. Before cutting the tool, build a few complete units from the frozen files to confirm assembly, finish and wireless performance.

## Sources

- [Bambu Lab](https://bambulab.com/en-us)
- [JLC3DP: 3D Printing Capabilities](https://jlc3dp.com/capabilities/3d-printing-service)
- [JLC3DP: painting resin prints FAQ](https://jlc3dp.com/)
- [JLCCNC: CNC Machining Capabilities](https://jlccnc.com/capabilities/cnc-machining-service)
- [JLC3DP: Urethane Casting](https://jlc3dp.com/services/urethane-casting)
- [Formlabs: Guide to Vacuum Casting](https://formlabs.com/blog/vacuum-casting-urethane-casting-polyurethane-casting/)
- [Protolabs: Improving Part Design with Uniform Wall Thickness](https://www.protolabs.com/resources/design-tips/improving-part-design-with-uniform-wall-thickness/)
- [Protolabs: Injection Molding Design Guidelines](https://www.protolabs.com/services/injection-molding/plastic-injection-molding/design-guidelines/)
- [Formlabs: 3D Printing Threads and Adding Threaded Inserts](https://formlabs.com/blog/adding-screw-threads-3d-printed-parts/)
- [Espressif: ESP32-S3 PCB Layout Design](https://docs.espressif.com/projects/esp-hardware-design-guidelines/en/latest/esp32s3/pcb-layout-design.html)
- [JLCPCB: ESP32 Antenna Design Guidelines](https://jlcpcb.com/blog/esp32-antenna-design-guidelines)
