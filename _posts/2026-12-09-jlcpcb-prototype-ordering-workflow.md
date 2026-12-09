---
layout: post
title: "Ordering Prototype Boards from JLCPCB: Files, DFM Checks and Assembly Without Surprises"
date: 2026-12-09
tags: [jlcpcb, pcb, pcba, prototyping, hardware, checklist]
description: "A JLCPCB prototype workflow from the ordering side: Gerber and drill files, DFM review, BOM and CPL for assembly, parts choice, and checks before you pay."
---

This post covers the part of hardware work that sits between a finished layout and a board on your bench: preparing the files, getting them through the fab's checks, ordering assembly, and catching mistakes before they cost a week. I'm writing it from the angle of someone who orders prototypes and works with the board designer and the fab, not as the layout engineer. Most problems at this stage come from files and communication, not from the design itself.

All file requirements below come from JLCPCB's own help center (linked at the end). JLCPCB changes fees and options regularly, so I don't quote prices. Check the current quote on their site.

## The deliverables you need from the designer

For a bare PCB:

- **Gerber files** (RS-274X) for every copper layer, both solder masks, both silkscreens, and the board outline. For KiCad, JLCPCB's guide lists F.Cu, B.Cu (plus every inner layer in the stackup), F.Mask, B.Mask, F.Silkscreen, B.Silkscreen and Edge.Cuts.
- **Drill files** in Excellon format. JLCPCB's KiCad guide specifies millimeters and absolute origin.
- **Paste layers** (F.Paste, B.Paste) if you'll order a stencil or assembly.
- Everything in **one .zip (or .rar) with English filenames**, which JLCPCB's uploader requires.

For assembly (PCBA), add:

- **BOM** (.csv, .xls or .xlsx) with at least **Comment** (value), **Designator**, **Footprint**, and the **LCSC/JLCPCB part number**.
- **CPL** (pick-and-place / centroid) with **Designator, Mid X, Mid Y, Rotation, Layer**, coordinates in **millimeters**, top and bottom in **one file**.

JLCPCB publishes per-tool guides (KiCad, EAGLE, EasyEDA and others) for exporting these. KiCad's native BOM and position exports use different column names (`Reference`, `PosX`, `Rot`...), so either rename the headers or use the JLCPCB Fabrication Toolkit plugin that their KiCad guide describes.

## Pre-upload checks

These are cheap to do and catch the most common delays.

- [ ] **Board outline is one closed contour.** JLCPCB's KiCad guide stresses this. A gap in Edge.Cuts is a classic reason for a file query
- [ ] **DRC run with the fab's rules.** Ask the designer to set design rules from JLCPCB's published capabilities (min track/space, via and drill sizes) *before* routing, not after
- [ ] **Open the Gerbers in a viewer** (KiCad's GerbView or the fab's online viewer) and look at every layer: missing silkscreen, inverted masks, cutouts in the right place
- [ ] **Designators match between BOM and CPL**, including case. JLCPCB's file-preparation advice says only parts present in both files are recognized, and mismatched case can leave parts as "unselected". Their BOM page also notes they convert designators to upper case, so never rely on case to distinguish two parts
- [ ] **No duplicate designators** in the BOM
- [ ] **CPL units consistent** (all mm)
- [ ] **Every BOM line has an orderable part** in the JLCPCB library, or is marked as not placed

## DFM: use the tools, then still look yourself

JLCPCB offers a DFM checking tool (JLCDFM) and an online Gerber viewer at upload. The fab's engineers also review files after you pay and will email a query if something doesn't match their capabilities.

DFM tools catch geometric problems: spacing, annular ring, drill-to-copper, slivers. They don't know your intent. Things to check by eye:

- Polarity marks and pin-1 indicators visible in the silkscreen, not hidden under a part
- Fiducials present if the board will be machine-assembled
- Test points and debug headers accessible after assembly (UART, SWD, boot-mode pins: see the bring-up checklist post)
- Connectors at the board edge where the enclosure expects them

## Picking parts with assembly cost in mind

JLCPCB's parts library splits parts into **Basic** and **Extended**:

- **Basic** parts (common passives, diodes, small transistors and similar) stay loaded on the pick-and-place machines.
- **Extended** parts need a feeder loaded for your job, and that incurs a per-unique-part loading fee.
- **Preferred Extended** parts are former Basic parts that are now hand-loaded but, per JLCPCB's FAQ, are exempt from the loading fee on Economic PCBA.

For a prototype, the practical consequence: every unique Extended part number adds a fixed cost per order regardless of quantity. Ask the designer to prefer Basic parts for passives and generic parts where the electrical spec allows. That decision belongs at schematic capture, not after layout.

Package size matters too. JLCPCB's own example shows a 10 kΩ resistor that's a Basic part in 0402 and 0603 but Extended (and Standard-PCBA-only) in 0201.

## Economic vs Standard PCBA

JLCPCB offers two assembly tiers:

- **Economic PCBA**: lower setup cost, aimed at simple prototypes. Per JLCPCB, it supports parts 0402 and larger. A single 0201 part, or features like V-cut panels, pushes the order to Standard.
- **Standard PCBA**: higher setup cost, broader capabilities, and a feeder fee on every unique part (Basic or Extended).

Check which tier your design qualifies for early. For a small prototype order, the tier often matters more than any other line on the quote. JLCPCB's pricing page also explains a handling fee that applies when an order qualifies for both tiers.

## Options worth ticking

- **Confirm Parts Placement**: JLCPCB sends you a placement preview to approve before assembly. It costs a small fee. Use it on every first build, and check pin-1 and polarity on every IC, diode, LED and polarized capacitor. Rotation offsets between CAD libraries and the fab's library are common, and this is where you catch them.
- **Confirm production file** (where offered) for the bare board, so you see the fab's processed Gerbers.
- **Stencil**: needed if you'll assemble or rework some parts yourself.

## Working with the designer and the fab

- **One owner per order.** Decide who uploads, who answers file queries, and who approves placement. Queries that sit unanswered pause the order.
- **Answer queries with marked-up screenshots**, not paragraphs.
- **Keep a revision log**: Gerber zip hash, BOM/CPL versions, order number and the options chosen. When rev B arrives, you'll want to know exactly what changed.
- **Order a few extra bare boards** for rework practice and for checking mechanical fit.

## When the boards arrive

- [ ] Visual inspection against the placement preview
- [ ] Unpowered rail-to-GND resistance checks
- [ ] Current-limited first power-up
- [ ] Then the bring-up checklist for the board's MCU or SoC

## Ordering checklist

- [ ] Gerbers + Excellon drills, one zip, English filenames
- [ ] Closed board outline; DRC against JLCPCB capabilities
- [ ] BOM (Comment, Designator, Footprint, LCSC part #) and CPL (Designator, Mid X, Mid Y, Rotation, Layer; mm)
- [ ] Designators match in BOM and CPL, no duplicates
- [ ] Basic/Preferred Extended parts where possible
- [ ] Economic vs Standard tier understood
- [ ] Confirm Parts Placement on first builds
- [ ] Revision log updated

## References

- JLCPCB Help Center: https://jlcpcb.com/help
- PCB capabilities: https://jlcpcb.com/capabilities/pcb-capabilities
- Gerber and drill files from KiCad 9: https://jlcpcb.com/help/article/how-to-generate-gerber-and-drill-files-in-kicad-9
- BOM and CPL from KiCad 10: https://jlcpcb.com/help/article/how-to-generate-the-bom-and-centroid-file-from-kicad
- BOM file requirements: https://jlcpcb.com/help/article/bill-of-materials-for-pcb-assembly
- BOM / CPL preparation recommendations: https://jlcpcb.com/help/article/advice-for-bom-and-cpl-files-preparation
- PCB Assembly FAQs (Basic, Extended, Preferred Extended): https://jlcpcb.com/help/article/pcb-assembly-faqs
- PCBA price details (Economic vs Standard): https://jlcpcb.com/help/article/pcb-assembly-price
- JLCPCB blog, reducing prototype assembly cost (0201 vs 0402 example): https://jlcpcb.com/blog/reduce-pcb-assembly-cost-prototype
- JLCDFM: https://jlcdfm.com/
