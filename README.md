# OpenWrt on a Juniper SRX210HE2

A retired Juniper SRX210HE2 firewall, now running OpenWrt 25.12 from its own internal flash. OpenWrt never supported this board, so the port needed a new network switch driver, five kernel patches, a device tree and a 752-byte program to get past the locked boot process.

This is a write-up of how it works and what went wrong. **The source code is not in this repository yet**, so you cannot install from here. The register-level notes are in [HARDWARE.md](HARDWARE.md).

| | |
|---|---|
| Device | Juniper SRX210HE2, board ID `0x056C` (the only model tested) |
| Processor | Cavium Octeon CN5020, 2 cores at 600 MHz, big-endian MIPS64 |
| Memory and storage | 2 GB RAM, 2 GB internal flash |
| System | OpenWrt 25.12, Linux 6.12.122 |
| Bootloader | Juniper U-Boot 1.1.6, never modified |
| New code | About 1,200 lines |

## What works

| Works | Does not work |
|---|---|
| All 8 Ethernet ports, with real link and speed | Fan speed control (it runs at its default) |
| USB and internal flash | Mini-PIM slot |
| Reboot and hardware watchdog | ExpressCard slot |
| Temperature sensor and clock | VLANs and bridging in the switch chip (the CPU does both) |
| Front LEDs and both buttons | |
| Upgrades that keep settings, and rescue over TFTP | |

**Speed:** 305 Mbit/s from the internet side to the home side, over a line of about 300 Mbit/s, with one core at about 93%. It will not fill a gigabit line.

## Why OpenWrt

New versions of Junos no longer support it. pfSense and OPNsense need an x86 processor. FreeBSD dropped MIPS after version 13. OpenWrt is maintained, made for routers, and already runs on the same processor family in the Ubiquiti EdgeRouter Lite.

## How it starts

Juniper's U-Boot always runs one built-in command and ignores any saved replacement. That command copies whatever is in the Junos loader's slot into memory and runs it. So a small program, the boot shim, takes that slot:

1. **U-Boot** starts, scans USB and runs what it believes is the Junos loader.
2. **The boot shim** (752 bytes) checks that this is the U-Boot version it knows. It switches off a watchdog that would otherwise crash Linux, then asks U-Boot's own command system to load Linux. If a check fails, it returns to the U-Boot prompt.
3. **Linux** loads from a small FAT partition on the internal flash.
4. **OpenWrt** starts from the second partition, with space for settings after it.

U-Boot itself was never written to, so software mistakes could be fixed over the serial cable. Only the first 64 KB of the Junos loader's slot was replaced, after a backup. Junos cannot start while the shim is there.

## The hardest problems

Thirty problems stopped progress at some point. These taught me the most.

| Problem | Cause | Fix |
|---|---|---|
| The switch looked like a Marvell 88E6097 and returned nonsense | U-Boot's messages name a chip from other Juniper boards | Read U-Boot out over serial and disassembled it: the chip is a Marvell Prestera 98DX106 |
| Linux sent packets, but the PC received none | The switch wants an 8-byte tag on every frame to and from the CPU | New switch driver and tagger |
| Only one port passed traffic | U-Boot turns the switch ports off and brings back only the one it uses | The driver turns on all the front ports |
| Large copies stalled after about 10 MB | Full-size frames plus the tag were over the switch's size limit | Raised the limit to 1632 bytes |
| USB crashed or hung at start (5 failed tries) | Linux repeated hardware resets that U-Boot skips | Start USB the way U-Boot does, and reset the board through its control chip |
| The rescue image reported corrupt data | USB was writing to memory while Linux was still unpacking there | `initramfs_async=0`, so unpacking finishes before drivers start |
| The saved boot command was ignored | U-Boot always runs its built-in one | The boot shim |
| The boot shim did not start (3 tries) | Wrong function called, extra sections in the file, and the watchdog | Found the right function by the error text it uses, wrote a custom linker script and turned the watchdog off |
| Upgrades lost every setting | Settings were saved but never put back | Added the missing restore step |
| Tailscale restarted forever | A 32-bit size read as 64-bit on this big-endian CPU (`42949672960, want 10`) | Run it in userspace networking mode |

One that fooled me: a successful ping from the SRX was no proof it worked. The PC's Wi-Fi was on the same network range, so the home router was answering.

## Rescue over the network

This starts OpenWrt from memory and writes nothing. It needs a serial cable at 9600 baud, a TFTP server, and the network cable in **ge-0/0/0**, the only port U-Boot can use. Press Space within one second of `Press SPACE to abort autoboot`, then:

```text
setenv ipaddr <address for the SRX>
setenv serverip <address of your PC>
tftpboot 0x20000000 srx210-initramfs.elf
bootoctlinux 0x20000000 numcores=2 endbootargs console=ttyS0,9600
```

`srx210-initramfs.elf` is the rescue image from this port. Do not run `saveenv`, and never erase below `0xBFE00000`: that is U-Boot, and losing it means programming the flash chip from outside.

## What it does as a firewall

- **Four networks:** trusted, guest, smart devices and servers. The last three can reach only the internet.
- **Ad and phishing filter** for every network, about 357,000 domains. Ordinary DNS requests are sent through the router.
- **Blocklists** of about 44,000 known bad addresses, refreshed every night.
- **Remote access** through Tailscale, with no port opened to the internet.

## Still open

- Measuring speed on a gigabit line.
- Finding the fan control, and an unknown chip at I²C address `0x72`.
- Testing other SRX210 models. They may share the board, but nobody has checked.
- Going back to Junos: the steps are written down but not tested.
- Cleaning up the driver so it could be offered to OpenWrt.

## If you try something like this

1. Get the serial cable working before anything else.
2. Back up every flash chip before you write to one.
3. Start test builds from memory, so a bad one costs only a power cycle.
4. Do not trust chip names in boot messages.
5. Only do this on hardware you own.

---

By [Amanpreet Singh Matharu](https://amanpreetmatharu.com). See also my [Meraki MR36 teardown](https://github.com/Amanpreet-Ramgharia/meraki-mr36-teardown). Not connected with Juniper, Marvell or OpenWrt. No Juniper software is included.
