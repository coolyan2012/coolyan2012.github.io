---
layout: post
title: "Isolating Wi-Fi and BLE Communication Faults: A Layer-by-Layer Method"
date: 2026-12-09
tags: [wifi, ble, debugging, linux, wireless, methodology]
description: "A repeatable way to find where a wireless link actually breaks: power, RF, link, IP, transport or app. Standard Linux tools for Wi-Fi and BLE at each step."
---

"The Wi-Fi drops" and "BLE disconnects randomly" are symptoms, not bug reports. In the time it takes to argue about whose firmware is at fault, you can usually narrow the problem to one layer with tools that are already on any Linux box. This post is the method I use: split the path into layers, prove each layer good or bad with evidence, and only then dig in.

## The rules

1. **One variable at a time.** Change the firmware, the AP, the distance or the channel, but never two at once.
2. **Get timestamps on everything.** A log line without a time can't be correlated with a capture.
3. **Capture on both ends when you can.** Each side's logs tell you what that side *believes* happened. A sniffer tells you what was actually sent over the air.
4. **Reproduce before you fix.** If you can't trigger it on demand, first find a setup that makes it happen more often (distance, interference, load, an impairment box), then fix it.

## The layers

```
Application   — protocol timeouts, reconnect logic, state machines
Transport     — TCP retransmits, UDP loss, keepalives
IP / network  — DHCP, ARP/ND, routing, DNS, MTU
Link (MAC)    — association, authentication, roaming, BLE connection events
RF / PHY      — signal, noise, interference, channel, antenna, regulatory
Platform      — power rails, clocks, firmware loading, driver resets
```

Work from the bottom up when the link won't come up at all, and from the top down when it comes up and then misbehaves. Either way, the goal is the same: find the lowest layer that looks wrong.

## Platform: rule out the boring causes first

A surprising share of "wireless bugs" are power or firmware problems that show up as wireless symptoms.

```sh
dmesg -T | grep -iE 'firmware|wlan|wifi|bluetooth|hci|reset|timeout|crash'
journalctl -k -b --since "-30 min"     # on systemd systems
logread | grep -iE 'wlan|hostapd|wpa|bluetooth'   # on OpenWrt
```

Look for firmware load failures, "firmware crashed / restarting" messages, or bus errors (SDIO/PCIe/USB timeouts). If the radio itself resets, nothing above it matters yet. On custom hardware, check the radio's supply rail under transmit load with a scope. A rail that sags on TX bursts can cause resets that look random.

## RF: is the signal actually OK?

For a Linux Wi-Fi client:

```sh
iw dev wlan0 link              # SSID, BSSID, freq, signal, tx bitrate
iw dev wlan0 station dump      # per-peer: signal, tx retries, tx failed, rx/tx bitrate
iw reg get                     # regulatory domain actually in effect
iw dev wlan0 scan | grep -E 'BSS|freq|signal|SSID'   # what's around (needs root)
```

What to read from this:

- **Signal** in dBm alongside the **TX bitrate**. A low bitrate with a strong signal points at interference or a misbehaving peer rather than distance.
- **tx retries / tx failed** increasing quickly means frames aren't getting through.
- **Regulatory domain**: a wrong country setting limits channels and power, and can make an AP on a DFS channel invisible.

For BLE, the RSSI of advertisements and connection events gives you the same kind of first look. `bluetoothctl` shows RSSI during scans:

```sh
bluetoothctl
[bluetooth]# scan on
```

## Link: association, authentication, connection events

Watch the link layer live while reproducing:

```sh
iw event -t                         # connect/disconnect/roam events with timestamps
wpa_cli -i wlan0 status             # supplicant state
```

On the AP side (hostapd on OpenWrt):

```sh
logread -f | grep -E 'hostapd|wlan'
```

Disconnect messages include a **reason code**. Look it up in the IEEE 802.11 reason code table. That alone often separates "AP kicked the client" (for example inactivity, or a failed group key handshake) from "client left" (roaming decision, power save, local reset).

For BLE on Linux, `btmon` records everything crossing the HCI between the host stack and the controller:

```sh
sudo btmon -w /tmp/ble.btsnoop     # write a capture Wireshark can open
```

The **disconnection reason** in the HCI Disconnection Complete event is the BLE equivalent of the Wi-Fi reason code. "Connection timeout" (supervision timeout) means the link went silent too long, which is usually RF, a peer that stopped responding, or connection parameters that are too aggressive. "Remote user terminated" means the peer chose to disconnect, so look at the peer's logic. On Android, the developer option "Enable Bluetooth HCI snoop log" gives you the phone's side of the same conversation.

## Over the air: when both ends disagree

When both ends' logs contradict each other, use a sniffer.

For Wi-Fi, a second Linux machine with a card that supports monitor mode:

```sh
sudo iw phy phy0 interface add mon0 type monitor
sudo ip link set mon0 up
sudo iw dev mon0 set channel 36           # match the AP's channel (and width, see `iw help`)
sudo tcpdump -i mon0 -w /tmp/air.pcap
```

Open the capture in Wireshark and look at management frames (auth, assoc, deauth, disassoc), the EAPOL 4-way handshake, retries (the Retry flag), and the block-ack behavior. Encrypted data frames can't be read without the keys, but management frames and timing are visible. Not every chipset/driver supports monitor mode well, so check before you rely on it.

For BLE, a dedicated sniffer (several vendors offer Wireshark-compatible ones) can follow a connection, but needs to catch the connection setup to track channel hopping. Start the sniffer *before* the devices connect.

## IP and transport: the link is up, the app still fails

```sh
ip -s link show wlan0        # rx/tx errors and drops at the interface
ip neigh                     # ARP/ND: is the gateway resolved?
ping -c 100 -i 0.2 <gw>      # loss and jitter to the first hop
ping -M do -s 1472 <host>    # IPv4 path MTU test (1472 + 28 = 1500)
iperf3 -c <server> -t 30     # throughput; add -u -b 10M for UDP loss
ss -ti                       # per-socket TCP: rtt, retrans, cwnd
tcpdump -i wlan0 -w /tmp/ip.pcap host <peer>
```

If the first-hop ping is clean and the far-end ping isn't, the wireless link is probably not your problem. If DHCP renewals fail right after a roam, it's a link and IP interaction (look at timing in both captures).

## Application: make the failure observable

Many "random disconnects" are an application-level keepalive that's shorter than the time it takes the link to recover. Log your app's reconnect decisions with the same clock as the system logs. If the app gives up 3 seconds into a 5-second roam, the fix is in the app, not the radio.

## Write it down

For each investigation, keep a short record:

- [ ] Exact symptom and how often it happens
- [ ] Hardware, firmware and driver versions on both ends
- [ ] Topology and channel/band
- [ ] Which layer was proven good, and with what evidence
- [ ] The lowest layer that looked wrong
- [ ] Captures and logs, time-aligned

That record is what lets someone else (or you, in three months) pick up the problem without starting over.

## References

- Linux wireless documentation (iw, monitor mode, regulatory): https://wireless.docs.kernel.org/en/latest/
- iw manual/help: `iw help`; project page: https://wireless.docs.kernel.org/en/latest/en/users/documentation/iw.html
- hostapd / wpa_supplicant: https://w1.fi/
- BlueZ (btmon, bluetoothctl): https://github.com/bluez/bluez
- Wireshark 802.11 and Bluetooth capture docs: https://wiki.wireshark.org/CaptureSetup/WLAN and https://wiki.wireshark.org/CaptureSetup/Bluetooth
- Android Bluetooth HCI snoop log: https://source.android.com/docs/core/connect/bluetooth/verifying_debugging
