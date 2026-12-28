---
layout: post
title: "Holding a Paper Cup Without Crushing It: Humanoid Hand Modules vs. How Small Teams Ship Hardware in 2027"
date: 2026-12-28 17:00:00 +0800
tags: [robotics, humanoid, dexterous-hand, supply-chain, prototyping, jlcpcb, 3d-printing, shenzhen, hardware]
description: "What a humanoid hand needs to pick up a paper cup without crushing it: leadscrews and joint transmission, tactile sensing, motors and rotors, and the sample-to-pilot loop suppliers get stuck in. Then the practical side for small teams in 2027: quick-turn PCBA, printed shells and jigs, off-the-shelf modules, spray finishing and 10–50 pilot units before steel molds."
image: /assets/2026-12-28-humanoid-hand-modules-and-2027-prototyping/card1_en_optimus_3layers.png
---

*Compiled from public sources: a public supply-chain article summary on Tesla Optimus core components, shared on 2026-12-28, plus a public industry summary of the dexterous-hand supply chain. Company status (batch supply, small-batch delivery, trial production) is as reported in those summaries and hasn't been independently verified. Nothing here is a bench test, a teardown or a factory visit, and the images are AI concept visuals, not photos of real parts.*

![AI concept visual: the three hardware layers behind a humanoid hand holding a paper cup, plus the mass-production gate](/assets/2026-12-28-humanoid-hand-modules-and-2027-prototyping/card1_en_optimus_3layers.png)

## A paper cup is a harder test than it looks

Picking up a paper cup sounds trivial until you think about what the hand has to do. It has to move the fingers to the right place, judge how far away the cup is and what shape it is, close with enough force that the cup doesn't slip, and stop before the cup collapses. A rigid gripper can get away with "close until it stalls." A hand that handles soft, light, deformable things can't.

That's a useful way to read the humanoid supply chain, because each part of that motion maps to a different set of parts, and each set is at a different stage of production. The public breakdown I worked from splits it into three layers, with a mass-production check running underneath all three.

## Layer 1: execution and transmission, the parts that let it move

This is the leadscrews, the reducers and the heavy-load joint transmission parts. Their job is to turn motor rotation into controlled joint motion and to carry the load while doing it.

According to the public summary, Xinjian Transmission (新剑传动) has already reached batch supply of heavy-load joint transmission parts. Tuopu (拓普) and Sanhua Intelligent Controls (三花智控) are actively in trial production, but not yet in batch supply. Both come from automotive parts, and that's where the summary adds its most useful warning: car-parts experience doesn't drop straight into a robot joint. The space available and the loads involved are different, so the part has to be redesigned for the joint, not just reused.

## Layer 2: sensing, the parts that let it hold steadily

Vision comes first. Stereo or structured-light cameras estimate distance and shape, which is how the hand knows where to go and roughly what it's reaching for.

Then touch takes over. Tactile sensors or electronic skin read pressure at the contact point, and that's what tells the controller the cup is held but not squeezed. Vision can tell you the fingers reached the cup. It can't reliably tell you how hard they're pressing once the fingers hide the contact.

In the dexterous-hand breakdown, tactile sensing is named as one of the core cost items, next to the motors. It also notes a wear issue: in industrial use, tactile rubber skins may need replacing after roughly 100,000 grasps. That's a third-party industry figure, but it points at something practical. A sensing layer is also a consumable.

## Layer 3: drive and control, the parts that give the joint its force

Motors, motor rotors and the drive electronics. The public summary says JL Mag (金力永磁) has delivered motor rotors in small batches.

Drive placement matters more than people expect. On a dexterous hand, the driver boards can sit inside the palm or back in the forearm. Palm placement shortens the wiring to the motors. Forearm placement moves weight and heat away from the hand, at the cost of longer cable runs through the wrist. Neither is free, and the choice shows up later as a weight, thermal and assembly problem.

## The bottom strip: sample, pilot, redesign, re-sample

Under all three layers sits the same loop: sample verification, then a small-batch pilot, then a redesign, then sending samples again.

This is the part I'd pay the most attention to. A supplier can show a working sample and still be a long way from steady volume. The summary says it plainly: development progress is not the same as actual purchase volume. Batch orders for these companies depend on customer validation, so a trial-production announcement shouldn't be read as a landed, stable order.

If you follow humanoid hardware as an investor, a buyer or a builder, the question to ask isn't "does it work?" It's "which pass through the loop is this, and who signed off on it?"

## Zooming into the hand: the modules you can actually name

The hand is where these layers get packed into the smallest space, so it's worth listing the physical parts:

- **Coreless motors** as the power source. The public dexterous-hand summary names Moons' (鸣志电器) and Zhaowei (兆威机电) here.
- **Micro precision leadscrews**, which turn rotation into linear motion with good force control, but take up space. Hengli Hydraulic (恒立液压) and Bestar (贝斯特) are named.
- **High-strength fiber tendon cables**, often UHMWPE, which are light and route easily through fingers, but wear over time and make control harder as they stretch. Nanshan Fashion (南山智尚) is named.
- **Reducers**, planetary or harmonic, plus linkages and gears.
- **Tactile pads and electronic skin** on the fingertips and palm.
- **Driver boards**, in the palm or in the forearm, as above.

Two transmission styles compete here. Leadscrews give precise force control and cost volume. Tendons save weight and space and cost you long-term consistency. Most real hands end up mixing approaches, and the trade-off is decided by packaging and lifetime, not by which one looks better on a diagram.

The same summary puts the dexterous hand at about 14% of a Tesla robot's total cost, with motors and tactile sensing as the main expenses, and estimates China dexterous-hand sales at about 19,200 units in 2025, rising past 430,000 by 2030. Treat both as third-party industry estimates.

![AI concept visual: a small-team hardware path for 2027, from quick-turn PCBA and printed shells to sourcing, finishing and pilot units](/assets/2026-12-28-humanoid-hand-modules-and-2027-prototyping/card2_en_maker_2027_stack.png)

## What a small team can actually do in 2027

Most of us aren't building a humanoid hand. But the lesson from that loop carries over directly: the design isn't finished when the first sample works. It's finished when a small batch survives assembly and real handling. The good news is that the tools for running that loop cheaply are now within reach of a two- or three-person team.

**Boards: quick-turn 2–4 layer PCB and PCBA.** For most driver, sensor and controller boards, 2 to 4 layers is enough. JLCPCB handles fabrication and SMT assembly, and LCSC lets you buy parts from single pieces and match a BOM in one order. That makes a board revision a matter of days rather than a purchasing project. The usual traps are still the boring ones: wrong footprint, a part that's out of stock at assembly time, and a connector orientation nobody checked.

**Shells, jigs and soft molds: 3D printing.** A Bambu Lab printer can turn out a new housing revision in hours, and the same printer is good for the things people forget: assembly jigs, alignment fixtures, cable guides, and printed molds for casting soft parts like silicone grips or pads. For a pilot run, a printed jig that holds the board and shell in the same position every time often saves more trouble than a prettier enclosure.

**Modules: buy what's already on the shelf.** Huaqiangbei and LCSC are full of off-the-shelf servo, wireless, camera and sensor modules. For a pilot batch, using a proven module usually beats designing that function yourself. Check the footprint, the pinout and the revision before you commit, because module versions change quietly.

**Finish: sanding and spray paint.** A printed shell straight off the bed reads as a prototype. Sanding, filler primer and a careful spray finish can get a small batch close to a product look without any tooling. It's slow hand work, and the finish quality varies from unit to unit, which is itself worth learning before you commit to a molded surface.

**Pilot: 10–50 units before steel molds.** Build a small batch, assemble it the way it would be assembled later, and let real people handle it. That's where you find the screw boss that cracks, the cable that rubs, the lid that doesn't sit flat, the paint that chips at the edge. Fix those, and only then pay for steel injection molds. A mold locks in whatever mistakes you haven't found yet.

## My take

The big suppliers and the small teams are stuck on the same problem, just at different scales. Getting a part to work once is the easy half. Getting it to come out the same way across a batch, after redesigns, is the half that decides whether anything gets ordered or sold.

So for 2027, I'd rather see a small team show 20 finished, spray-painted pilot units with a known list of fixes than a polished render of a final product. The units tell you where the design really is.

---

*PlayYan keeps public hardware notes on Shenzhen sourcing, prototyping and robot modules at [coolyan2012.github.io](https://coolyan2012.github.io/). If you spot an error in the supply-chain details above, or want to compare notes on a pilot run, you can reach me at coolyan2012@gmail.com.*
