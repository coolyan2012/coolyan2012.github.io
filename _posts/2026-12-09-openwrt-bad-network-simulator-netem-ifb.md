---
layout: post
title: "Build a Bad-Network Simulator on OpenWrt with tc, netem and ifb"
date: 2026-12-09
tags: [openwrt, networking, netem, testing, linux, how-to]
description: "Turn an OpenWrt router into a repeatable bad-network box: add delay, jitter, loss and rate limits in both directions with tc, netem and an ifb device."
---

If your device only ever gets tested on a clean office network, the field will find your bugs for you. A cheap OpenWrt router placed between the device under test (DUT) and the rest of the network makes a decent impairment box: you can add latency, jitter, packet loss, reordering and bandwidth caps, and run the same profile every time.

This post sets that up with the standard Linux tools: `tc`, the `netem` qdisc, and an `ifb` device for the receive direction.

## The topology

```
[DUT] --- LAN/Wi-Fi --- [OpenWrt box] --- WAN --- [upstream network / server]
```

Everything the DUT sends or receives crosses the OpenWrt box. Impairments go on the box's LAN-side interface. On a default OpenWrt install, that's the bridge `br-lan`. Check yours:

```sh
ip -br link
ip -br addr
```

If you test over Wi-Fi, remember the Wi-Fi link has its own retries and rate adaptation. That's realistic, but it adds variables. For clean, repeatable numbers, connect the DUT by Ethernet first, then add Wi-Fi later as a separate test.

## Packages

On OpenWrt 25.12 (apk):

```sh
apk update
apk add tc-full kmod-sched-core kmod-sched kmod-netem kmod-ifb ip-full
```

On 24.10 replace `apk add` with `opkg install`. Notes on the choices:

- `tc-full` rather than `tc-tiny`: the full build is the safe choice for netem's options.
- `kmod-netem` depends on `kmod-sched`, which depends on `kmod-sched-core`. Core includes the ingress qdisc, the `u32` and `matchall` classifiers, and the `mirred` action, which are all needed for the ifb redirect.
- `kmod-ifb` is built with `numifbs=0` in OpenWrt, so no `ifb0` appears automatically. You create it with `ip link add`, which is why `ip-full` is on the list (the BusyBox `ip` applet may not handle `type ifb`).

Install kmods only from your release's own feed; see the previous post on why kmod versions must match.

## Egress: traffic toward the DUT

A qdisc only shapes traffic that is *leaving* an interface. Traffic leaving `br-lan` is traffic going *to* the DUT, so the downlink is the easy half:

```sh
# 80 ms ± 20 ms delay, normally distributed, 1% random loss, toward the DUT
tc qdisc add dev br-lan root netem delay 80ms 20ms distribution normal loss random 1%
```

Inspect and change it on the fly:

```sh
tc -s qdisc show dev br-lan
tc qdisc change dev br-lan root netem delay 200ms 50ms distribution normal loss random 5%
tc qdisc del dev br-lan root
```

`tc -s` shows sent/dropped counters, which is how you confirm the qdisc is actually catching traffic.

## Ingress: traffic from the DUT, via ifb

You can't attach netem to the receive side of an interface directly. The standard trick is to redirect ingress packets to an Intermediate Functional Block device and shape them on the ifb's egress:

```sh
ip link add ifb0 type ifb
ip link set ifb0 up

tc qdisc add dev br-lan handle ffff: ingress
tc filter add dev br-lan parent ffff: matchall action mirred egress redirect dev ifb0

# uplink impairment: traffic from the DUT
tc qdisc add dev ifb0 root netem delay 80ms 20ms distribution normal loss random 1%
```

Now both directions are impaired independently. Asymmetric profiles are often more realistic than symmetric ones. A cellular uplink, for example, is usually tighter than the downlink.

## Useful netem options

From the `tc-netem(8)` man page:

```sh
# fixed delay
netem delay 100ms

# delay with jitter and 25% correlation between successive delays
netem delay 100ms 10ms 25%

# random loss
netem loss random 2%

# bursty loss with the Gilbert-Elliott model (p, r, 1-h, 1-k)
netem loss gemodel 1% 10% 70% 0.1%

# duplicate, corrupt
netem duplicate 0.5% corrupt 0.1%

# reorder: 25% of packets sent immediately, the rest delayed 10ms
netem delay 10ms reorder 25% 50%

# rate limit inside netem
netem rate 2mbit delay 40ms
```

A few behaviors to be aware of:

- **Jitter causes reordering.** netem's internal queue (tfifo) releases packets in order of their computed send time, so with large jitter a later packet can get a smaller delay and overtake an earlier one. The man page's fix if you want jitter without reordering is to attach a `pfifo` child under netem (`tc qdisc add dev eth0 parent 1:1 pfifo limit 1000` after creating netem with `handle 1:`).
- **Reorder needs delay.** The man page is explicit: for any reordering to work, some delay is necessary, and if the delay is shorter than the gap between packets you won't see reordering at all.
- **Run netem on a middlebox, not on the sender.** The man page warns that TCP Small Queues on the sending host can make results unrealistic when netem runs on that host. A separate OpenWrt box between DUT and server avoids this.
- **Rate limiting in netem vs tbf/htb.** `netem rate` is convenient. If you need a more realistic bottleneck queue (buffer size, burst), put netem under an `htb` or `tbf` class instead. Start with netem `rate` and only go further if the test calls for it.
- **Loss on TCP isn't the same as loss on UDP.** TCP retransmits and backs off, so 2% loss looks like slow throughput and latency spikes. UDP apps see the gaps directly. Test both if your product uses both.

## Make profiles a script, not a memory

The value of an impairment box is repeatability. Put profiles in a script:

```sh
#!/bin/sh
# /root/netsim.sh  usage: netsim.sh <clean|lossy|satellite|congested> [lan-if]
IF=${2:-br-lan}
IFB=ifb0

clear_all() {
  tc qdisc del dev "$IF" root 2>/dev/null
  tc qdisc del dev "$IF" ingress 2>/dev/null
  tc qdisc del dev "$IFB" root 2>/dev/null
}

setup_ifb() {
  ip link show "$IFB" >/dev/null 2>&1 || ip link add "$IFB" type ifb
  ip link set "$IFB" up
  tc qdisc add dev "$IF" handle ffff: ingress
  tc filter add dev "$IF" parent ffff: matchall action mirred egress redirect dev "$IFB"
}

apply() {  # $1 = downlink netem args, $2 = uplink netem args
  clear_all; setup_ifb
  tc qdisc add dev "$IF" root netem $1
  tc qdisc add dev "$IFB" root netem $2
}

case "$1" in
  clean)     clear_all ;;
  lossy)     apply "delay 30ms 10ms loss random 3%" "delay 30ms 10ms loss random 3%" ;;
  satellite) apply "delay 300ms 20ms rate 20mbit" "delay 300ms 20ms rate 3mbit" ;;
  congested) apply "delay 120ms 60ms distribution normal loss gemodel 1% 10% 70% 0.1% rate 5mbit" \
                   "delay 120ms 60ms distribution normal loss random 2% rate 1mbit" ;;
  *) echo "usage: $0 <clean|lossy|satellite|congested> [lan-if]"; exit 1 ;;
esac
tc -s qdisc show dev "$IF"; tc -s qdisc show dev "$IFB" 2>/dev/null
```

The profile numbers above are placeholders to show the syntax. They are not measurements of any real network. Pick values from your product's requirements or from the networks your users actually have.

## Verify the box, then test the DUT

Before trusting results, check that the simulator does what you think:

```sh
# from a PC on the LAN side
ping -c 50 <server-ip>
iperf3 -c <server-ip> -t 20          # PC -> server (uplink impaired by ifb0)
iperf3 -c <server-ip> -t 20 -R       # server -> PC (downlink impaired by br-lan)
```

Compare RTT and throughput with the profile off and on. The added RTT should be roughly the sum of downlink and uplink delay. If only one direction changes, your ingress redirect isn't working. Check `tc -s filter show dev br-lan parent ffff:` and the ifb counters.

## Gotchas

- **Flow offloading.** With hardware flow offloading enabled (on SoCs that support it), established forwarded flows can be handled by the switch/packet engine instead of the CPU, so your qdiscs never see them. If counters don't move or impairments seem to vanish after the first few packets, turn off software and hardware flow offloading in the firewall settings while testing.
- **Changes don't survive a reboot.** That's usually what you want for a test box. Run the script by hand or from a hotplug/rc.local hook if you need persistence.
- **CPU limits.** netem holds packets in memory and timers fire per packet. A small router can become the bottleneck at high packet rates. Watch `top` during throughput tests.
- **SQM conflicts.** If `sqm-scripts` is installed and active on the same interface, it owns the root qdisc. Disable SQM on the impairment interface.

## References

- tc-netem(8): https://man7.org/linux/man-pages/man8/tc-netem.8.html
- tc(8): https://man7.org/linux/man-pages/man8/tc.8.html
- OpenWrt package tree (25.12.6): https://downloads.openwrt.org/releases/25.12.6/
- OpenWrt kernel module definitions (`kmod-sched-core`, `kmod-netem`, `kmod-ifb`): https://github.com/openwrt/openwrt/tree/openwrt-25.12/package/kernel/linux/modules
- OpenWrt SQM guide (for comparison): https://openwrt.org/docs/guide-user/network/traffic-shaping/sqm
