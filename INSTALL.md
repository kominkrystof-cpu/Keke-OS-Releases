Keke OS — Installation Guide
============================

This document describes how to install Keke OS on real hardware.

## Recommended hardware

- ThinkPad X240 (SATA disk, e1000e NIC) — tested and preferred
- ThinkPad T440P
- X380 Yoga (NVMe — experimental, not fully supported)

## Method 1: Ventoy USB (easiest)

1. Prepare a USB flash drive with Ventoy (https://www.ventoy.net).
2. Copy `kekeos.iso` (from GitHub Releases) to the Ventoy partition.
3. Boot from the flash drive.
4. In the Ventoy menu, select `kekeos.iso`.
5. Keke OS boots into the Keke Shell.
6. Login: `root` / password `1234` (set on first boot).

## Method 2: Raw ext4 image to USB/disk

```bash
# WARNING: This completely overwrites the target device.
sudo dd if=keke-rootfs.img of=/dev/sdX bs=4M status=progress
sudo sync
```

Replace `/dev/sdX` with your target device. Boot from it.

## First boot

On first boot, Keke OS will:

1. Detect the Arch rootfs (label `keke-os`).
2. Skip the initramfs population (Arch rootfs is never overwritten).
3. Move `/dev`, `/proc`, `/sys`, `/run`, `/tmp` into the new root.
4. Perform `pivot_root` into the persistent storage.
5. Prompt for a root password (Arch default is locked).
6. Launch the Keke Shell at `/`.

## Troubleshooting

| Symptom | Likely cause |
|---------|--------------|
| Blinking cursor after GRUB | Kernel/param issue. Try `earlyprintk=vga,keep loglevel=7 nomodeset` |
| `VFS: Cannot open root device` | Rootfs label missing. Ensure image was written correctly |
| Module load `errno=8` | Kernel/module version mismatch |
| No network | e1000e/virtio_net module not loaded; check `/proc/cmdline` |

## License

- Keke OS userspace: Proprietary / All Rights Reserved
- Linux kernel + `/dev/kekeos` module: GNU GPLv2
