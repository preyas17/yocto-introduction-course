# Assignment Notes: Raspberry Pi 4 U-Boot Build from Source

## Overview & Build Setup

For Lecture 2, I built **U-Boot `v2024.10`** from upstream source for **Raspberry Pi 4 Model B** (64-bit ARM / `arm64`), prepared the Raspberry Pi GPU firmware blobs and `config.txt`, flashed a FAT32 SD card, and verified the boot sequence over a USB-UART serial console to the `U-Boot>` prompt.

- **Target board:** Raspberry Pi 4 Model B (`0xc03111`, BCM2711)
- **U-Boot release:** `v2024.10` (`rpi_arm64_defconfig`)
- **Host toolchain:** Bootlin AArch64 glibc stable (`aarch64--glibc--stable-2026.08-1`), `aarch64-linux-gcc` `15.3.0` (`GNU ld (GNU Binutils) 2.45.1`)
- **Cross-compile environment:** `ARCH=arm64`, `CROSS_COMPILE=aarch64-linux-`
- **Deliverables directory:** [`02-uboot/`](02-uboot/) (`02-uboot/u-boot/` and `02-uboot/firmware/` are kept locally on disk for upcoming lectures and excluded from Git via [`02-uboot/.gitignore`](02-uboot/.gitignore)).

---

## Steps Performed (Session Walkthrough)

### 1. Set Up Serial Console Tools & USB-UART Wiring

Installed PuTTY tools on the Ubuntu host and verified UART connection settings (`115200` baud) on `/dev/ttyUSB0`:

```text
Red wire: 5V | Black wire: GND | White wire: RXD | Green wire: TXD | Yellow / Brown wire: RTS | Blue wire: CTS
```

![Raspberry Pi 4 USB-UART serial connection](02-uboot/Raspberry_pi_UART_connetion.jpg)

```bash
sudo add-apt-repository universe
sudo apt update
sudo apt install putty putty-tools
sudo putty
screen /dev/ttyUSB0 115200
```

### 2. Clone Upstream U-Boot (`v2024.10`)

Cloned a shallow single-branch checkout of U-Boot `v2024.10` inside `02-uboot/`:

```bash
cd ~/Downloads/iomico/Lectures/yocto-introduction-course/02-uboot
git clone --depth=1 --branch v2024.10 https://source.denx.de/u-boot/u-boot.git
```

### 3. Identify Board Architecture & `defconfig`

Checked `doc/board/broadcom/raspberrypi.rst` in the U-Boot tree:
- Raspberry Pi 4 Model B is a **64-bit (`arm64`)** target.
- `rpi_arm64_defconfig` targets 64-bit Raspberry Pi boards (3B, 3B+, 4B, 400, CM3, CM3+, CM4, Zero 2 W) using the firmware-provided device tree.

### 4. Configure and Cross-Compile U-Boot Out-of-Tree

Generated an out-of-tree configuration in `u-boot/build/` and cross-compiled with the Bootlin AArch64 toolchain:

```bash
cd u-boot/
make O=build rpi_arm64_defconfig

# Host dev headers required by U-Boot host tools
sudo apt update
sudo apt install libgnutls28-dev libssl-dev

# Export Bootlin cross-compiler prefix and target arch
export CROSS_COMPILE=aarch64-linux-
export ARCH=arm64

# Build into the out-of-tree build/ directory (keeping u-boot/ source tree clean)
make O=build -j$(nproc)
```

Produced artifacts in `02-uboot/u-boot/build/`:
- `u-boot.bin` (`628,504` bytes)
- `arch/arm/dts/bcm2711-rpi-4-b.dtb` (`36,792` bytes)
- `u-boot` (ELF 64-bit LSB pie executable, ARM aarch64, statically linked, with debug_info)

#### Issues Encountered & Resolved During Build
1. **Working directory for `defconfig`:** Initially ran `make O=build rpi_arm64_defconfig` in `02-uboot/` instead of `02-uboot/u-boot/`. Switching into `u-boot/` resolved it.
2. **Cross-compiler prefix mismatch:** Initially exported `CROSS_COMPILE=aarch64-linux-gnu-`, which was not installed. Verified `which aarch64-linux-gcc` (from `/home/preyas/Downloads/iomico/toolchain/aarch64--glibc--stable-2026.08-1/bin` in `~/.bashrc`) and switched to `export CROSS_COMPILE=aarch64-linux-`.
3. **Missing host SSL/GnuTLS headers:** Installed `libgnutls28-dev` and `libssl-dev` so U-Boot host tools compiled cleanly.

### 5. Fetch Raspberry Pi Firmware Blobs

Cloned a shallow checkout of the Raspberry Pi firmware repository inside `02-uboot/` (after removing an accidental clone at the course repo root with `rm -rf firmware/`):

```bash
cd ~/Downloads/iomico/Lectures/yocto-introduction-course/02-uboot
git clone --depth=1 --single-branch --branch master https://github.com/raspberrypi/firmware.git
```

### 6. Collect Boot Files & Write `config.txt`

Gathered the U-Boot outputs and Raspberry Pi 4 firmware files into `/home/preyas/Downloads/iomico/build/`:

| File | Source | Size | Purpose |
| --- | --- | --- | --- |
| `u-boot.bin` | `02-uboot/u-boot/build/u-boot.bin` | 628,504 B | U-Boot binary loaded as `kernel` by GPU firmware |
| `bcm2711-rpi-4-b.dtb` | `02-uboot/u-boot/build/arch/arm/dts/bcm2711-rpi-4-b.dtb` | 36,792 B | Device Tree Blob for Raspberry Pi 4 Model B |
| `start4.elf` | `02-uboot/firmware/boot/start4.elf` | 2,233,760 B | BCM2711 (RPi 4) VideoCore GPU firmware |
| `fixup4.dat` | `02-uboot/firmware/boot/fixup4.dat` | 5,368 B | SDRAM split / fixup data matching `start4.elf` |
| `disable-bt.dtbo` | `02-uboot/firmware/boot/overlays/disable-bt.dtbo` | 1,073 B | Frees PL011 UART for serial console (`overlays/`) |
| `config.txt` | Created in `build/` | 65 B | Bootloader configuration for RPi 4 firmware |

`config.txt`:

```ini
enable_uart=1
kernel=u-boot.bin
arm_64bit=1
dtoverlay=disable-bt
```

### 7. Flash SD Card, Boot Raspberry Pi 4, and Capture Serial Output

Prepared a single MS-DOS FAT32 partition on the SD card, copied `start4.elf`, `fixup4.dat`, `bcm2711-rpi-4-b.dtb`, `u-boot.bin`, `config.txt` to the boot root and `disable-bt.dtbo` to `overlays/`, synced/unmounted, booted the Raspberry Pi 4 Model B with the USB-UART adapter attached, and recorded the serial console output into [`02-uboot/bootlog.txt`](02-uboot/bootlog.txt) (`vi bootlog.txt`).

---

## Reproducible Build Commands (Reference)

Run inside `02-uboot/`:

```bash
# 1. Add Bootlin AArch64 toolchain to PATH (already in ~/.bashrc)
export PATH="/home/preyas/Downloads/iomico/toolchain/aarch64--glibc--stable-2026.08-1/bin:$PATH"

# 2. Clone U-Boot v2024.10 and configure for 64-bit Raspberry Pi
git clone --depth=1 --branch v2024.10 https://source.denx.de/u-boot/u-boot.git
cd u-boot
make O=build rpi_arm64_defconfig

# 3. Cross-compile U-Boot out-of-tree
export CROSS_COMPILE=aarch64-linux-
export ARCH=arm64
make O=build -j$(nproc)

# 4. Clone Raspberry Pi firmware blobs
cd ..
git clone --depth=1 --single-branch --branch master https://github.com/raspberrypi/firmware.git
```

---

## Checkpoint Questions

- **Shallow (`--depth=1 --branch v2024.10`) vs. full clone:** A shallow single-branch clone is much faster and uses far less disk space when building a single known release tag, while a full clone preserves commit history needed for `git log`, `git bisect`, switching older tags, or upstream development.
- **DTB naming pattern (`*-rpi-<NUM>-<LETTER>.dtb`):** Raspberry Pi 4 Model B uses `bcm2711-rpi-4-b.dtb`; Raspberry Pi 2 Model B uses `bcm2836-rpi-2-b.dtb`.
- **RPi 4 vs. RPi 1/2/3 firmware files:** Raspberry Pi 4 boots from its on-board SPI EEPROM, so it does **not** need `bootcode.bin` on the SD card. It uses `start4.elf` and `fixup4.dat` (specific to the BCM2711 VideoCore VI GPU on RPi 4), whereas RPi 1/2/3 use `bootcode.bin`, `start.elf`, and `fixup.dat`.

---

## Boot Log ([`02-uboot/bootlog.txt`](02-uboot/bootlog.txt))

![PuTTY serial output on /dev/ttyUSB0 showing U-Boot 2024.10 prompt](02-uboot/bootlog.png)

```text
U-Boot 2024.10 (Dec 08 2026 - 20:26:21 +0530)

DRAM:  948 MiB (effective 3.9 GiB)
RPI 4 Model B (0xc03111)
Core:  177 devices, 17 uclasses, devicetree: board
MMC:   mmc@7e300000: 0, mmc@7e340000: 1
Loading Environment from FAT... Card did not respond to voltage select! : -110
** Bad device specification mmc 0 **
In:    serial,usbkbd
Out:   serial,vidconsole
Err:   serial,vidconsole
Net:   eth0: ethernet@7d580000

PCIe BRCM: link up, 5.0 Gbps x1 (SSC)
starting USB...
Bus usb@7e980000: USB DWC2
Bus xhci_pci: Register 5000420 NbrPorts 5
Starting the controller
USB XHCI 1.00
scanning bus usb@7e980000 for devices... 1 USB Device(s) found
scanning bus xhci_pci for devices... 2 USB Device(s) found
       scanning usb for storage devices... 0 Storage Device(s) found
Hit any key to stop autoboot:  0 
Card did not respond to voltage select! : -110
No EFI system partition
No EFI system partition
Failed to persist EFI variables
No EFI system partition
Failed to persist EFI variables
No EFI system partition
Failed to persist EFI variables
** Booting bootflow '<NULL>' with efi_mgr
Loading Boot0000 'mmc 1' failed
EFI boot manager: Cannot load any image
Boot failed (err=-14)
Card did not respond to voltage select! : -110
ethernet@7d580000 Waiting for PHY auto negotiation to complete......... TIMEOUT !
bcmgenet: PHY startup failed: -110
ethernet@7d580000 Waiting for PHY auto negotiation to complete......... TIMEOUT !
bcmgenet: PHY startup failed: -110
U-Boot> 

```
