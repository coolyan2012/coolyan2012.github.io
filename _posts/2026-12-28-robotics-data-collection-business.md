---
layout: post
title: "Is Robot Data Collection a Business? What DROID's 350 Hours Actually Cost in People"
date: 2026-12-28 12:00:00 +0800
tags: [robotics, lerobot, so-101, datasets, imitation-learning, business]
description: "DROID's 350 hours of robot data took 50 collectors, 13 institutions and 12 months. A look at what large datasets cost to collect, what LeRobot tooling lowers, and the open questions on quality, calibration metadata and who pays."
image: /assets/2026-12-28-robotics-data-collection-business/cover_4x5.png
---

*Compiled from public sources: the [DROID paper (arXiv 2403.12945)](https://arxiv.org/abs/2403.12945), the [DROID project site](https://droid-dataset.github.io/), the [Open X-Embodiment paper (arXiv 2310.08864)](https://arxiv.org/abs/2310.08864), [LeRobot issue #5329](https://github.com/huggingface/lerobot/issues/5329) and the [LeRobot recording docs](https://huggingface.co/docs/lerobot/il_robots), checked on 2026-12-28. PlayYan has no SO-101 or Franka rig on the bench. Nothing here is a measured result, and there are no revenue figures because I haven't found any public ones I trust.*

![Schematic of the DROID collection rig and its headline numbers](/assets/2026-12-28-robotics-data-collection-business/cover_4x5.png)

## The short version

Robot learning people like to talk about models and GPUs. But when you read how the big open datasets were made, the expensive part is people. DROID, one of the most diverse open manipulation datasets, has about 350 hours of interaction data. It took 50 human collectors, 13 institutions and 12 months to get there.

So if you're asking "can collecting robot data be a business?", the real question is: can you sell human teleoperation hours, plus logistics, plus quality control, at a price someone will pay? The arm is the cheap part.

## What DROID took

From the paper and project site:

- **76k demonstration trajectories**, about **350 hours** of interaction data
- **564 scenes** across North America, Asia and Europe
- **50 data collectors** at **13 institutions**, over **12 months**
- The task count is 84 in the arXiv v2 abstract and 86 on the project site, so I'd quote it as "about 85"

Every site used the same hardware: a Franka Panda 7-DoF arm, two adjustable ZED 2 stereo cameras, a ZED Mini on the wrist, and an Oculus Quest 2 with controllers for teleoperation. All of it sits on a portable, height-adjustable desk so the team can move between scenes quickly.

The authors are direct about cost. Collecting manipulation data in many places "poses logistical and safety challenges and requires substantial investments in hardware and human labour." That's why, they say, most policies are still trained on data from a small number of environments.

## A simple division (and why it's not a rate)

350 hours divided by 50 collectors is about **7 hours of dataset per collector over a year**.

That isn't a productivity number. Collectors weren't full-time, and the figure hides everything that doesn't end up in the dataset: setting up a new scene, calibrating cameras, resetting objects between takes, failed demos and travel. But even as a rough signal, it says something. Getting hours of *usable, varied* data is slow, and the slowness is human.

The other ratio worth noticing: 76k trajectories in 350 hours is an average of under 20 seconds per trajectory. Short tasks, many repetitions, many scenes. That's what the dataset is buying: variety, not long takes.

## What LeRobot tooling actually lowers

If you started a small collection project today, the [LeRobot recording workflow](https://huggingface.co/docs/lerobot/il_robots) removes a lot of the software work: recording teleoperated episodes from a leader arm, a standard dataset format, and hosting on the Hugging Face Hub, where datasets tagged LeRobot are already public.

On hardware, an SO-101 leader/follower pair is far cheaper than a Franka Panda setup. That brings the entry cost down for a solo builder or a small team.

What it doesn't lower is the human part. Someone still has to teleoperate every episode, reset the scene, check the take and move to the next scene. A cheaper arm changes the capital cost. It barely touches the labour cost.

## The quality problem nobody prices in yet

[LeRobot issue #5329](https://github.com/huggingface/lerobot/issues/5329), opened in November and still open, makes a point that matters a lot if data is ever bought and sold. A LeRobot dataset doesn't record how its arm was set up: not the joint zeros and not the servo gains.

On an SO-101, a person sets each joint zero by hand during calibration, so no two arms have the same zeros. Gains can differ too. A policy trained on one arm can then miss on another, not because the model is wrong but because the hardware is slightly different. The issue calls it a real-to-real gap. The proposed answer is an optional hook so `lerobot-record` stores each robot's calibration and servo settings with every episode.

For a data buyer, this is the difference between "300 episodes" and "300 episodes I can trust on my arm." If collection becomes a service, calibration metadata is probably part of what you'd have to deliver.

## Bigger datasets, same lesson

[Open X-Embodiment](https://arxiv.org/abs/2310.08864) went the other way: instead of one shared rig, it pooled existing datasets from many labs and many robot types. That spreads the collection cost across institutions that already paid it. It also shows how much value sits in data that was expensive for someone to collect and then given away for research.

Both approaches agree on one thing. Large, varied robot data comes from many people in many places over a long time.

## So, is it a business?

Here's my view, and I'd like to be argued with: **robot data collection is a logistics and quality business that happens to use robots.** If it works as a business, it'll look more like a field-services company than a software startup. You would sell scheduled operator hours, scene variety, reset discipline and clean metadata.

The open questions I can't answer from public sources:

1. **Who pays?** Research labs mostly collect their own or use open data. Companies training policies might pay, but I haven't found public pricing per hour or per episode.
2. **What's the unit?** Per hour of teleoperation, per accepted episode, or per task with an acceptance test?
3. **How is quality checked?** Failed takes, camera sync, calibration drift. Who rejects bad episodes, and who pays for them?
4. **Licensing.** Most large datasets are released openly. A paid dataset needs clear terms on reuse and redistribution.
5. **Arm-to-arm transfer.** Until calibration and gains travel with the data (see #5329), data from many cheap arms may be worth less than it looks.

## If you're building a collection rig

The boring setup problems come before any of this: power, serial ports, servo IDs, calibration and bus read errors. I keep a free diagnostic script for SO-101, [so101-doctor](https://github.com/coolyan2012/so101-doctor), that walks through those layers. The README has an optional paid review if you want a second pair of eyes on your logs. It won't fix a rig for you, but it can help narrow down where it's failing.

If you've been paid to collect robot demos, or paid someone else to, I'd really like to hear how you priced it.
