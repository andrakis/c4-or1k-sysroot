# c4-or1k-sysroot

The kernel and files of **Linux on OpenRISC 1000** for c4's page
(`https://andrakis.github.io/c4/libjs/web/?system=linux-openrisc1000`, and the
C4PC hypervisor's `linux-openrisc1000` machines). The page runs Sebastian
Macke's [jor1k](https://github.com/s-macke/jor1k) emulator (BSD) and fetches
these files one at a time, as Linux opens them, over its 9p filesystem.

This is a copy of [jor1k-sysroot](https://github.com/s-macke/jor1k-sysroot)
(by way of andrakis/jor1k-sysroot 61ce22c), served from GitHub Pages on the
same origin as the site.

## What is here

| path | what |
|---|---|
| `or1k/vmlinux.bin.bz2` | Linux 4.1.0-rc6 for OpenRISC 1000, as jor1k ships it |
| `or1k/basefs/`, `or1k/basefs.json` | busybox and /etc: the files loaded first |
| `fs/`, `fs.json` | the rest of the root filesystem, one file each (`.bz2` where compressed), and its list |

## What was left out of jor1k-sysroot, and why

- `usr/share/games/frontier`: Frontier: Elite II's data and engine. It is a
  commercial game, not ours to give.
- `usr/share/games/monkey`: the Monkey Island VGA demo for the Amiga. It is a
  LucasArts demo, and we hold no permission to host it. Its entry is also gone
  from `home/user/scummvmrc`.
- `usr/share/mikmod/mod`: 21 tracker modules, each under its author's own
  terms.
- The SMP kernel, RTEMS and RISC-V images, which the page does not use.

`fs.json` no longer lists any of these. The menu's entries for Frontier and
Monkey Island will find nothing.

## Licences

- **The repository's layout and scripts:** MIT, Sebastian Macke (`LICENSE`).
- **The Linux kernel:** GPLv2. It is the binary jor1k-sysroot ships, built
  from Sebastian Macke's OpenRISC Linux tree (`4.1.0-rc6-00213-gcb3a9bd-dirty`).
  The upstream sources are at https://github.com/openrisc/linux and in
  jor1k's own repositories. "-dirty" means the build had local changes that
  this copy cannot name.
- **The userland**, built for or1k-linux-musl, is under its projects' own
  licences: busybox, bash, gcc and binutils, perl, python, ruby, git, vim,
  X.Org, SDL, mplayer, ... and much of it is GPL or LGPL. Their sources are
  the upstream releases of the versions installed (see each program's
  `--version`). None of them is modified here.
- **Doom's shareware data** (`usr/share/games/doom/doom1.wad`): id Software's
  shareware terms; unmodified copies may be given away. prboom and
  prboom.wad are GPL.
- **"9:05"** (`usr/share/frotz/905.z5`): by Adam Cadre, freeware.
- **toppler** and **Frodo**: GPL. No C64 ROMs are included.

c4's own code is not here: it is in [andrakis/c4](https://github.com/andrakis/c4)
(`libjs/or1k.js`, `libjs/or1k/README.md`).
