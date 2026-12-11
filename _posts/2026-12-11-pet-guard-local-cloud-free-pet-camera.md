---
layout: post
title: "pet-guard-local: a pet camera that counts meals without the cloud"
date: 2026-12-11
tags: [home-assistant, self-hosted, yolo, mqtt, pets, open-source]
description: "An open-source, 100% local pet camera: YOLO cat/dog detection on CPU, food-bowl and no-go zone events, and Home Assistant MQTT discovery. What is verified and what is not."
image: /assets/pet-guard-local/cover_4x5.png
---

![pet-guard-local pipeline schematic](/assets/pet-guard-local/cover_4x5.png)

*Schematic, not a product photo.*

Most "smart" pet cameras sell a subscription for a feature that is, underneath, very small: notice that a cat is in frame, notice that it is standing at the bowl, and tell you about it. That is a detection box and a polygon. A normal CPU can do it at home, and the video never has to leave your network.

So I wrote **[pet-guard-local](https://github.com/coolyan2012/pet-guard-local)**, an Apache-2.0 Python service for Home Assistant and other self-hosted setups.

## How it works

1. **Frames in.** OpenCV reads a USB webcam, an RTSP URL, or a video file.
2. **Detection on CPU.** A YOLO nano model (YOLO11n exported to ONNX) runs on ONNX Runtime. Only two COCO classes matter: cat (15) and dog (16). No GPU is required.
3. **Feet, not boxes.** The bottom-center of each box, roughly where the paws are, is tested against polygons you draw in YAML. A tall cat whose head overlaps the bowl area from behind should not count as eating; its feet decide.
4. **Events.** Stay in a bowl zone long enough (`eating_seconds`, configurable) and you get an `eating_session` with start, end and duration. Step into a no-go zone like the sofa and you get `no_go_zone_alert`. There is also `pet_entered_zone` and `no_pet_seen_for_X_hours`.
5. **Out to Home Assistant.** MQTT discovery creates four entities: pet present, last meal, meals today and minutes eating today. Every event is also appended to `data/events.jsonl` on disk.

Two details that took more thought than the detector:

- **Dropouts.** Detection flickers. A one-second miss should not split one meal into two, so there is an `absence_grace_seconds` window.
- **Midnight.** `meals_today` resets at midnight in the timezone you set. A meal that crosses midnight is counted on the day the pet leaves the bowl, and only the minutes after midnight are added to that day.

## Try it with no camera

```bash
docker compose up --build
tail -f data/events.jsonl
```

This starts Mosquitto and a mock scene. The mock replaces the model with an orange-blob stand-in, so it is for checking zones and MQTT, not for judging detection. Point the Home Assistant MQTT integration at port 1883, and put a password on the broker before it is reachable from anywhere else.

A notification when the pet gets on the sofa is a plain MQTT-triggered automation filtered on `no_go_zone_alert`. The README has the YAML and a dashboard card.

## What is verified, and what is not

I would rather you know this before you spend an evening on it.

**Verified**

- 52 pytest tests pass (polygon hits, the meal state machine, MQTT discovery payloads, YOLO output decoding, the mock scene, a generated video file).
- YOLO11n scored 0.905 confidence on a cat photo.
- The Mosquitto MQTT flow works.

**Not tested yet**

- A live USB webcam.
- An RTSP camera stream.
- A live Home Assistant instance.
- RK3588 hardware. There is a conversion script and an `rknn` backend, but neither has run on a real board. The CPU ONNX path is the one the tests cover.

If you run it on a real camera, issues are very welcome, especially RTSP quirks and entity naming on your Home Assistant version.

## Why local matters here

A camera pointed at your living room is about the most private sensor in the house. Keeping inference on your own machine means no account, no telemetry, and no monthly fee for counting meals. The trade-off is that you own the setup: zones, broker security and updates are yours.

## What is next

- **Smart-feeder hook.** An ESPHome feeder on the same broker can react to `eating_session` events. The firmware is not in the repo yet.
- **Local daily summary.** A small local model reading `events.jsonl` and writing one paragraph about the day, with no cloud API.

## Need hands-on help?

The tool is free. If you want someone to review your integration or set it up on your hardware, paid help is described in the [README](https://github.com/coolyan2012/pet-guard-local#need-hands-on-help) (no guarantees). Contact: coolyan2012@gmail.com or [@coolyan2012](https://x.com/coolyan2012) on X.

*Disclosure: the code was written with substantial help from AI coding tools. The verified and not-tested lists above are the real state of the project as of this post.*
