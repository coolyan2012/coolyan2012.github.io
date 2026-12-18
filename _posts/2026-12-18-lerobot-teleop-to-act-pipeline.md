---
layout: post
title: "From Teleop to ACT Training: The 6-Stage LeRobot Pipeline and 4 Traps in the Official Docs"
date: 2026-12-18 10:00:00 +0800
tags: [robotics, lerobot, so-101, act, imitation-learning, teleoperation]
description: "A 6-stage schematic of the current Hugging Face LeRobot pipeline (calibrate, teleoperate, record, replay, train ACT, rollout) and the four silent traps documented in the official guides."
image: /assets/2026-12-18-lerobot-act-pipeline/cover_4x5.png
---

*PlayYan Robotics Lab, compiled from public sources. There is no physical SO-101 on the PlayYan bench, and nothing below is a hands-on training run or benchmark. Every command, parameter, and warning comes from the official Hugging Face LeRobot documentation (`il_robots`, `act`, `so101`) and the original ACT paper (Zhao et al., arXiv:2304.13705), checked on 2026-12-18.*

![Concept schematic: 6-stage LeRobot pipeline from lerobot-calibrate to lerobot-rollout with documented traps](/assets/2026-12-18-lerobot-act-pipeline/cover_4x5.png)

## Most bad ACT runs fail before the GPU starts

When people start with an SO-101 and Hugging Face LeRobot, the tempting part is jumping straight to training a policy. In practice, the official [Imitation Learning on Real-World Robots](https://huggingface.co/docs/lerobot/il_robots) guide makes something clear: the model itself is the most standardized piece of the chain. Almost every quiet failure mode lives upstream in calibration, camera setup, or recording cadence.

Below is the full six-stage CLI pipeline as currently documented, followed by the four decisions that actually decide whether a policy has a fair shot at working.

## The 6-stage pipeline at a glance

| Stage | Command | What it produces | What must line up before moving on |
|---|---|---|---|
| 1. Calibrate | `lerobot-calibrate` | Saved joint zero & range under `--robot.id` | Both leader and follower arms share the same physical reference pose |
| 2. Teleoperate | `lerobot-teleoperate` | Live leader-to-follower mirroring + `rerun` camera view | Smooth tracking and fixed cameras where the target object is clearly visible |
| 3. Record | `lerobot-record` | Timestamped local dataset + Hub upload (`YYYYMMDD_HHMMSS`) | Steady cadence near target `--dataset.fps` and consistent demonstrations |
| 4. Replay & Inspect | `lerobot-replay` + Dataset Visualizer | Physical playback of episode 0 on the follower arm | Recorded joint targets actually reproduce the task without glitches |
| 5. Train ACT | `lerobot-train --policy.type=act` | Policy checkpoints (`outputs/train/.../checkpoints`) | Sensible step count / checkpoint selection for your dataset size |
| 6. Rollout | `lerobot-rollout` | Autonomous execution (base, episodic, or sentry mode) | Exact same `--robot.id`, `--robot.cameras` keys & resolution, and task string |

## Why ACT is the default starting policy

Action Chunking with Transformers (ACT), introduced by Zhao et al. in [*Learning Fine-Grained Bimanual Manipulation with Low-Cost Hardware*](https://arxiv.org/abs/2304.13705), was designed specifically for low-cost, imprecise hardware where single-step imitation errors compound quickly. In the original ALOHA paper, ACT achieved 80–90% success across six real-world fine manipulation tasks (including opening a translucent condiment cup and slotting a battery) from roughly 10 minutes of demonstrations.

Per the [LeRobot ACT documentation](https://huggingface.co/docs/lerobot/act), the implementation stays lightweight:

- **~80M parameters**, combining a ResNet-18 vision backbone across multiple RGB camera views with a Transformer encoder and decoder.
- **Inputs**: RGB camera frames, current robot joint positions, and a latent style variable `z` (learned during training, set to zero at inference).
- **Output**: a chunk of `k` future actions rather than a single next-step command.
- **Training footprint**: included in base LeRobot, starts with batch size 8, and trains on a single CUDA GPU (or Apple silicon via `mps`, or remotely via `--job.target`).

## Four traps documented right in the official guides

### 1. The cadence and timestamp trap in `lerobot-record`

This is the easiest detail to miss. `lerobot-record` paces the control loop at `--dataset.fps` (30 Hz in the docs' examples, meaning a 33.3 ms budget per tick) and prints a cadence digest after every episode.

The [official cadence section](https://huggingface.co/docs/lerobot/il_robots) includes a direct warning: **a frame's timestamp is derived from its index, not wall clock.** If your loop only managed 25 Hz effective cadence, the saved dataset still claims 30 Hz—meaning the recorded motion is faster than reality.

In the docs' own example digest, `observe` (reading cameras and state) consumed **74.4% of loop work** (13.65 ms mean, 40.20 ms worst case on a 33.3 ms budget). If your `pacing headroom` is near zero, the loop is saturated and any slow camera frame slips the timing. Check the cadence summary before you upload or train.

### 2. Camera names and resolutions lock your dataset to rollout

When you pass `--robot.cameras="{ wrist: ..., top: ... }"`, those names become the dataset keys `observation.images.wrist` and `observation.images.top`. The policy trained on that dataset expects the exact same camera names and resolutions at `lerobot-rollout` time (otherwise you have to configure a Rename Map).

On placement, the LeRobot docs give a blunt rule of thumb: **you should be able to complete the task yourself by looking only at the camera images.** Fix the cameras mechanically before recording. Start with at least **50 episodes** (for example, 10 episodes per object location) with consistent grasping behavior. Only introduce variations—new angles, lighting, or grasp styles—after a baseline policy works.

### 3. Calibration is what makes data portable

Per the [SO-101 documentation](https://huggingface.co/docs/lerobot/so101), calibration sets each joint's mid-range zero and full travel range and stores it under `--robot.id`. That mapping isn't just for teleop comfort: it is what allows a neural network trained on one robot's joint space to run on another arm—and why `lerobot-rollout` requires the same `--robot.id` you used during recording.

### 4. The 100,000-step training default

Running `lerobot-train --policy.type=act` without specifying `--steps` defaults to **100,000 steps**. The official `il_robots` guide explicitly warns that this is usually more than a small dataset needs, noting that imitation learning typically converges within **5–10 epochs** over the data.

Because LeRobot tags pushed checkpoints by step (for example, `--policy.pretrained_revision=010000`), you don't have to blindly trust the final step—evaluate intermediate checkpoints rather than assuming more steps equals better grasps.

## Before you record: check the hardware layer

If your arm still throws serial, motor ID, calibration, or camera errors before you can even get a clean `lerobot-teleoperate` loop, don't burn time debugging ACT.

- **Free diagnostic CLI:** [coolyan2012/so101-doctor](https://github.com/coolyan2012/so101-doctor) checks SO-100/SO-101 servo bus, serial ports, calibration files, and cameras and outputs a structured report.
- **Need hands-on help reviewing a broken setup?** Remote help is available (log/config diagnosis from $49, remote setup from $99, deep troubleshooting from $149; no promises before seeing your setup) — see [About](https://coolyan2012.github.io/about/), email `coolyan2012@gmail.com`, or DM [@coolyan2012](https://x.com/coolyan2012).

## Sources

- Hugging Face LeRobot — Imitation Learning on Real-World Robots: <https://huggingface.co/docs/lerobot/il_robots>
- Hugging Face LeRobot — ACT (Action Chunking with Transformers): <https://huggingface.co/docs/lerobot/act>
- Hugging Face LeRobot — SO-101 Setup & Calibration: <https://huggingface.co/docs/lerobot/so101>
- Zhao et al. (2023), *Learning Fine-Grained Bimanual Manipulation with Low-Cost Hardware*: <https://arxiv.org/abs/2304.13705>
