Keke OS — Official Releases
===========================

This is the public download page for Keke OS binaries.

Keke OS is an Arch-like operating system with a custom static C++ `/init`
(PID 1), Keke Shell, retro XP Luna GUI, custom kernel syscall `#472`, and
`/dev/kekeos`. It runs official Arch packages (`pacman`) natively while
keeping its own identity and a security model inspired by OpenBSD.

## Downloads

All release files are available via **GitHub Releases** on this repository:

- `kekeos.iso` (~3.1 GB) — Ventoy-compatible ISO image
- `keke-rootfs.img` (~3.0 GB) — Raw ext4 rootfs image (label `keke-os`)
- `vmlinuz` (~17 MB) — Arch Linux kernel
- `keke-initramfs.cpio.gz` (~5.3 MB) — Initramfs with Keke kernel modules
- `kekeos-mod.ko` (~376 KB) — Keke kernel module (`/dev/kekeos`)
- `linux-7.1.2-keke.tar.xz` (~156 MB) — Modified Linux kernel source (GPLv2)

## Installation

### Ventoy USB (recommended)

1. Prepare a USB flash drive with Ventoy (https://www.ventoy.net).
2. Copy `kekeos.iso` to the Ventoy partition on the flash drive.
3. Boot from the flash drive and select `kekeos.iso` in the Ventoy menu.
4. Login: `root` / password `1234` (set on first boot).

### Raw ext4 image (direct to USB/disk)

```bash
# WARNING: This overwrites the target device completely.
sudo dd if=keke-rootfs.img of=/dev/sdX bs=4M status=progress
sudo sync
```

Replace `/dev/sdX` with your target device (e.g. `/dev/sdb`). Boot from it.

## Hardware support

- ThinkPad X240 (SATA, e1000e NIC) — preferred
- ThinkPad T440P
- X380 Yoga (NVMe — experimental, not fully supported yet)

## Source code

### Keke OS userspace (`keke-src/`) — Proprietary

The userspace source code (`keke-src/` directory in the main Keke-OS
repository) is proprietary, all rights reserved by the author
(Kryštof Komín). It is NOT included in this repository.

### Modified Linux kernel — GPLv2

The modified Linux kernel (with Keke syscall #472 and `/dev/kekeos`)
is available as `linux-7.1.2-keke.tar.xz` in GitHub Releases under GPLv2.

Complete corresponding source code for the modified kernel is provided
in this archive. The Keke OS userspace source code is proprietary and
is not part of this binary distribution.

If you need a complete source offer, see `src-offer/source-offer.txt`
or contact the author: komin.krystof@gmail.com

## License

- Linux kernel + modified kernel: GNU GPLv2
- Keke OS userspace (`keke-src/`): Proprietary / All Rights Reserved
- Arch packages: their own upstream licenses

## Contact

Author: Kryštof Komín (komin.krystof@gmail.com)
