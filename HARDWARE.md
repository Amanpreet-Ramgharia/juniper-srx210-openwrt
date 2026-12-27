# SRX210HE2 hardware notes

Found on one unit (board ID `0x056C`) from U-Boot's output, a disassembled U-Boot copy and tests from Linux. None of it comes from Juniper documentation, and other SRX210 models may differ.

## Memory map

| Address | Contents |
|---|---|
| `0xBFC00000` | U-Boot (640 KB used). Never write here |
| `0xBFE00000` | Junos loader slot (1 MB), now the boot shim |
| `0xBFFFE000` | U-Boot settings (8 KB) |
| `0x1FBF0000` (physical) | Board control chip (CPLD) |
| `0x20000000` | Where the kernel is loaded |

U-Boot's built-in command is `cp.b 0xbfe00000 0x100000 0x100000; bootelf 0x100000`.

The serial console is `serial@1180000000800`, 9600 8N1, with a 600 MHz clock.

## I²C bus 0

| Address | Device |
|---|---|
| `0x48` | LM75 temperature sensor |
| `0x51` | Juniper ID EEPROM. Read it byte by byte: combined reads, as `i2cdump` does, can hang the bus |
| `0x68` | DS1672 clock |
| `0x72` | Unknown. Not a PCA954x. Never written to |

## USB

The Octeon USB controller (12 MHz crystal) feeds a 3-port hub: the internal flash, behind an ST72682 USB-to-NAND bridge, and the two front ports. U-Boot leaves the controller running, so `usb stop` must run before Linux starts.

## Switch: Marvell Prestera 98DX106

It sits at address 0 on SMI bus 0 and has 32-bit registers, reached indirectly:

| Operation | Steps |
|---|---|
| Read | Put the address in SMI registers 4 (high) and 5 (low), wait for bit 0 of register 31, read data from 6 (high) and 7 (low) |
| Write | Address in 0 and 1, data in 2 and 3, wait for bit 1 of register 31 |

Register `0x50` reads `0x11AB`, Marvell's ID. **Reading a block that does not exist hangs the interface until power-off.**

| Register | Address | Use |
|---|---|---|
| Port MAC control 0 | `0x0A800000 + (port << 8)` | Bit 0 turns the port on; bits 14:2 set the largest frame, in 2-byte units |
| Port MAC status | `0x0A800010 + (port << 8)` | Bit 0 link, bit 1 1000 Mbit/s, bit 2 100 Mbit/s, bit 3 full duplex |
| PHY address, ports 0–5 | `0x04004030` | 5 bits per port |
| PHY address, ports 6–11 | `0x04804030` | 5 bits per port |

### Port map

| Front port | Switch port | PHY | Speed |
|---|---|---|---|
| ge-0/0/0 | 9 | 7 | 10/100/1000 |
| ge-0/0/1 | 8 | 6 | 10/100/1000 |
| fe-0/0/2 | 5 | 5 | 10/100 |
| fe-0/0/3 | 4 | 4 | 10/100 |
| fe-0/0/4 | 3 | 3 | 10/100 |
| fe-0/0/5 | 2 | 2 | 10/100 |
| fe-0/0/6 | 1 | 1 | 10/100 |
| fe-0/0/7 | 0 | 0 | 10/100 |
| CPU | 63 | none | 1000 |

### The 8-byte tag

It goes between the source MAC address and the EtherType.

| Bits of the first word | Field |
|---|---|
| 31:30 | Command: 0 to CPU, 1 from CPU, 3 forward |
| 29 | The frame carries VLAN information |
| 28:24 | Device number |
| 23:19 | Port number |
| 15:13 | Priority |
| 12 | A second word follows |
| 11:0 | VLAN ID |

The Octeon reads the start of this tag as a length and drops the frame. Clear `LENERR_EN` (bit 50) in `PIP_PRT_CFG` for the port.

## Kernel patches

| Patch | What it does |
|---|---|
| 950 | Adds the switch driver and tagger to the kernel |
| 952 | Lets Octeon restarts run extra reset steps, so the board control chip is reset too |
| 953 | Replaces a USB register read that crashed after a warm reset |
| 954 | Starts USB the way U-Boot does |
| 955 | Starts the hardware watchdog before USB, so a hang reboots the box |

For the reset, clear and then set mask `0x1B` in CPLD register 2. The mask belongs to this board ID, so do not assume it on another model.
