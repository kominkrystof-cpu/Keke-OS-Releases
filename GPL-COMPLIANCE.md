Keke OS — GPL Compliance
=========================

Keke OS includes a modified Linux kernel with:

- Custom syscall #472 (`keke_cmd`)
- Character device `/dev/kekeos` (Keke OS interface)

This modified kernel is distributed under the GNU General Public License
version 2 (GPLv2). The complete corresponding source code for the modified
kernel is provided as `linux-7.1.2-keke.tar.xz` in GitHub Releases.

## Source code availability

The modified kernel source code in this archive is the complete
corresponding source under GPLv2. You are free to modify and redistribute
it under the terms of the GPLv2.

## Keke OS userspace — Proprietary

The Keke OS userspace source code (`keke-src/` directory) is NOT part of
this distribution and is proprietary, all rights reserved by the author
(Kryštof Komín, komin.krystof@gmail.com). It is not covered by the GPL.

## Arch packages

Arch Linux packages installed in the rootfs keep their own upstream
licenses. They are installed as separate packages and are not merged into
Keke source code.

## Contact

For source code requests or GPL compliance questions, contact:
komin.krystof@gmail.com
