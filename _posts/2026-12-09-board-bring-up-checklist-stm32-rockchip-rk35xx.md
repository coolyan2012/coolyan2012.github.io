---
layout: post
title: "Board Bring-Up Checklists: STM32 and Rockchip RK3568 / RK3576 / RK3588"
date: 2026-12-09
tags: [embedded-linux, bring-up, rockchip, stm32, u-boot, checklist]
description: "Step-by-step bring-up checklists for a new STM32 MCU board and a Rockchip RK35xx Linux board: power, clocks, debug access, boot, and the order to test things."
---

Bring-up goes faster when you test in a fixed order and don't move on until each step is proven. Most lost days come from skipping ahead: debugging a Linux driver on a board whose rail is out of spec, or chasing a "dead" MCU that's actually held in reset. Below are two checklists I'd use as a starting point, one for an STM32 MCU board and one for a Rockchip RK3568/RK3576/RK3588 board, plus the commands that go with them.

They're generic. Always check your own schematic, the SoC datasheet and the board vendor's docs. Those override anything here.

## Before power: both board types

- [ ] Schematic, layout and BOM revision match the physical board (check silkscreen rev)
- [ ] Visual inspection under magnification: polarity of diodes/electrolytics/tantalums, IC pin-1 orientation, solder bridges on fine-pitch parts
- [ ] Resistance from each rail to GND measured *unpowered*. A near-zero reading means a short; find it before applying power
- [ ] Bench supply with current limit set just above expected idle current
- [ ] Debug access ready: USB-UART adapter at the right voltage level (usually 3.3V), SWD probe for MCUs
- [ ] A bring-up log (spreadsheet or text) to record each measurement and result

## STM32 bring-up

**1. Power and reset**

- [ ] Apply power with current limit; check idle current against expectation
- [ ] Measure every rail: VDD, VDDA, VDDUSB/VDDIO2 if present, VBAT
- [ ] NRST: high when idle, pulls low when you press reset
- [ ] BOOT0 state: in most STM32 families, BOOT0 = 0 boots user flash and BOOT0 = 1 selects system memory (the ROM bootloader). Some newer families use option bytes in place of, or in addition to, the pin. Check the reference manual for your part

**2. Debug connection (SWD)**

Connect SWDIO, SWCLK, GND, and ideally NRST (needed for connect-under-reset). With STM32CubeProgrammer's CLI:

```sh
STM32_Programmer_CLI -c port=SWD                 # connect, prints device ID and flash size
STM32_Programmer_CLI -c port=SWD mode=UR         # connect under reset
```

ST's documentation describes connect-under-reset (`mode=UR`) as useful "when the target contains a code that disables the JTAG/SWD pins". It's the first thing to try when a board that previously connected stops responding.

- [ ] Device ID read correctly; flash size as expected
- [ ] If it won't connect: check NRST wiring, lower the SWD frequency (`freq=` option), and check that the target is powered (the probe doesn't power it)

**3. First firmware**

```sh
STM32_Programmer_CLI -c port=SWD mode=UR -d blinky.elf -v -g
```

(`-d` downloads, `-v` verifies, `-g` starts execution.)

- [ ] A minimal image first: GPIO toggle plus UART print. Nothing else
- [ ] Measure the GPIO toggle with a scope to confirm the clock tree. If the toggle frequency is off by a fixed ratio, your HSE/PLL configuration doesn't match the actual crystal
- [ ] Switch to HSE (external crystal) only after HSI works; confirm the crystal starts

**4. ROM bootloader as a fallback**

If SWD is unavailable, the system-memory bootloader can program flash over USART, USB DFU, I2C, SPI or CAN depending on the part (ST AN2606 lists which per device). Set BOOT0 high, reset, and connect with CubeProgrammer over UART or USB. AN2606 also notes the bootloader cannot run when readout protection Level 2 is set.

**5. Peripherals, one at a time**

- [ ] UART console at the intended baud
- [ ] Each bus (I2C/SPI) with a logic analyzer: check addresses ACK, clock rate, voltage levels
- [ ] Wireless module (if any): power, reset/enable pins, host interface responds, then RF
- [ ] Low-power modes last. They often break debug access, so keep a connect-under-reset path

## Rockchip RK35xx bring-up

**1. Power sequencing**

RK3568, RK3576 and RK3588 boards typically use a PMIC plus discrete regulators, and the rails have to come up in the order given in the SoC's hardware design guide.

- [ ] Each rail at the expected voltage, in the expected order (scope several rails at once on power-up)
- [ ] PMIC I2C address responds (once you have a console)
- [ ] Idle current sane before DDR is initialized

**2. Debug UART**

Radxa's documentation states that for its Rockchip-based boards the default debug console is **1500000 8N1, no flow control**. That's the usual Rockchip default, but confirm your board's U-Boot/kernel config. Check that your USB-UART adapter actually supports 1.5 Mbaud. Radxa notes some CP210x and PL2303 based adapters have baud-rate limits.

```sh
picocom -b 1500000 /dev/ttyUSB0
# or
minicom -D /dev/ttyUSB0 -b 1500000
```

- [ ] Power on with the console attached. Any output from the BootROM/DDR init stage is a big milestone
- [ ] No output at all: check UART level, TX/RX swap, GND, and whether the board is in Maskrom (see below)

**3. Maskrom and flashing**

Maskrom mode is the SoC BootROM's USB recovery mode. It's used when there's no valid bootloader, or deliberately via a Maskrom button or by holding the boot flash off. On Radxa boards: hold the Maskrom button, apply power, release, then connect the OTG port to the PC.

With `rkdeveloptool` on Linux (per Radxa's docs):

```sh
sudo rkdeveloptool ld                      # should list a device with Vid=0x2207 ... Maskrom
sudo rkdeveloptool db <soc>_spl_loader.bin # download the loader to RAM (initializes DDR)
sudo rkdeveloptool wl 0 system.img         # write image starting at sector 0 of the boot media
sudo rkdeveloptool rd                      # reboot
```

The loader file is SoC-specific and comes from the board vendor or Rockchip's `rkbin` repository. Use the one that matches your SoC.

- [ ] `rkdeveloptool ld` sees the device in Maskrom
- [ ] `db` succeeds. If DDR init fails here, suspect DDR power, the DDR config/loader version for your memory type, or layout issues; the console usually prints DDR init messages
- [ ] Image written and verified; board boots from eMMC/SD

**4. Boot chain**

The usual chain is BootROM → DDR init (TPL) and SPL → TF-A (BL31) → U-Boot → Linux kernel. Mainline U-Boot supports many RK3568, RK3576 and RK3588 boards. Its Rockchip documentation explains building with a BL31 and, where U-Boot can't initialize DRAM itself, Rockchip's DDR binary from `rkbin` as `ROCKCHIP_TPL`. For SD card boot, the documented write is:

```sh
sudo dd if=u-boot-rockchip.bin of=/dev/sdX seek=64
sync
```

- [ ] U-Boot prompt reached; `mmc list`, `mmc info` show the boot media
- [ ] Correct device tree loaded (check the model string in the boot log)
- [ ] Kernel boots to a shell on the serial console

**5. Linux peripherals**

Bring up in order of dependency:

- [ ] Clocks/regulators: `cat /sys/kernel/debug/clk/clk_summary`, `cat /sys/kernel/debug/regulator/regulator_summary` (debugfs mounted)
- [ ] Storage: eMMC/SD/NVMe stable under load (`fio` or a large `dd` with verify)
- [ ] Ethernet: link speed (`ethtool eth0`), then throughput (`iperf3`)
- [ ] USB host/OTG: enumeration in `dmesg`, `lsusb -t`
- [ ] Wi-Fi/BT module: power/enable GPIOs, SDIO/PCIe enumeration, firmware loading (see my driver stack post)
- [ ] PCIe: `lspci -vv` link width/speed as designed
- [ ] Thermal: `cat /sys/class/thermal/thermal_zone*/temp` under sustained load
- [ ] Device tree: every disabled node is disabled on purpose

`dmesg -l err,warn` after each change. Deferred probes (`cat /sys/kernel/debug/devices_deferred`) quickly show drivers waiting on a missing regulator, clock or GPIO.

## Rules that save time

- Change one thing per boot, and log it.
- Keep a known-good image on a spare SD card.
- Compare with a vendor dev board running the same software whenever possible. If it fails there too, it's software.
- When a step fails, measure before you theorize.

## References

- Radxa UART serial console (1500000 8N1): https://docs.radxa.com/en/rock5/rock5b/radxa-os/serial
- Radxa Maskrom mode: https://docs.radxa.com/en/rock5/rock5b/low-level-dev/install-os/rkdevtool_maskrom
- Radxa rkdeveloptool usage: https://docs.radxa.com/en/rock5/rock5b/low-level-dev/install-os/rkdevtool_use
- U-Boot Rockchip documentation: https://docs.u-boot.org/en/latest/board/rockchip/rockchip.html
- rkdeveloptool source: https://github.com/rockchip-linux/rkdeveloptool
- Rockchip rkbin (loaders, DDR init, BL31): https://github.com/rockchip-linux/rkbin
- STM32CubeProgrammer: https://www.st.com/en/development-tools/stm32cubeprog.html
- STM32CubeProgrammer user manual (UM2237): https://www.st.com/resource/en/user_manual/um2237-stm32cubeprogrammer-software-description-stmicroelectronics.pdf
- ST AN2606, STM32 system memory boot mode: https://www.st.com/resource/en/application_note/an2606-introduction-to-system-memory-boot-mode-on-stm32-mcus-stmicroelectronics.pdf
