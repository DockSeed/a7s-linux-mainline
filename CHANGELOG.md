<!--
SPDX-License-Identifier: GPL-2.0-only
-->
# Changelog

Notable changes, one section per release. The format follows
[Keep a Changelog](https://keepachangelog.com/en/1.1.0/).

A tag is named `v<kernel version>-T<n>` for a test build or
`v<kernel version>-R<n>` for a release, for example `v7.3.0-R1`: the
version of the mainline kernel the recipe builds, as `uname -r` begins
(7.3 is `7.3.0`), a letter and a counter that starts again at 1 with each
new kernel version. Pushing such a tag builds it; the text of the draft
release is the section below with the same name.

## [7.3.11-R1] - 2027-01-01

Release: the recipe of 7.3.10-R2 on Linux 7.3.11.

### Changed

- The kernel is Linux 7.3.11 instead of 7.3.10. 7.3.11 carries
  1f72ce5236be ("pmdomain: sunxi: pck600: Initialize pd->pck in probe") by
  Alastair D'Silva, the same change as our
  `pmdomain-sunxi-sun55i-pck600-set-the-controller-of-each-domain`, so that
  patch is dropped.
- The two patches that follow it in the same driver are exported again
  (`a733-pck600-fix`, `a733-pck600-gpu-core`): only their index lines and one
  context line differ. 7.3.11 changes no other file that our patches change.
- The text of `drm-dp-end-the-crc-capture-when-the-crtc-is-off` now names
  ae39eae1ee00 ("drm/vblank: Stop drm_crtc_wait_one_vblank() when vblank is
  turned off"), which 7.3.11 carries: a wait that is running when the
  display is turned off ends at once; before, it could run into a timeout
  with a warning. This was not measured on the board; the code of the patch
  is unchanged.

## [7.3.10-R2] - 2026-12-27

Release: 7.3.10-R1 with a fix for Wi-Fi that stops under memory load, and
DisplayPort modes up to 300 MHz.

### Fixed

- USB 2.0 hosts: the controllers now use INCR16 instead of INCR8 bursts, as
  in a7s-linux-lts and the vendor kernel (`a733-usb-incr16`, contributed by
  Daniel Olano). Before, the Wi-Fi on USB1 stopped when the CPU and the GPU
  loaded the memory. Tested on the A7S with 7.3.10: without the fix Wi-Fi
  stopped about 45 s into the load (1 run), with it 3 of 3 runs of 5 minutes
  passed. USB0 gets the same setting and was not tested.

### Changed

- DisplayPort: pixel clocks up to 300 MHz are allowed (`a733-dp`,
  contributed by Daniel Olano). A 4K display can then use 3840x2160 at
  30 Hz (297 MHz), and may choose it by itself. Tested on the A7S with a TV
  over 4 lanes at 5.4 Gb/s.
- README: the project has no binaries in the repository; releases do carry
  the built kernel.
- CONTRIBUTING has rules for contributed patches, and AGENTS.md is new.

## [7.3.10-R1] - 2026-12-23

Release: the recipe of 7.3.8-R1 on Linux 7.3.10, with a fix for errors on the
SD card and eMMC.

### Changed

- The kernel is Linux 7.3.10 instead of 7.3.8. 7.3.10 carries
  64b7a47c24cd ("gpiolib: use the of_xlate() result when hogging lines"),
  Bartosz Golaszewski's fix, the same change as our `gpiolib-hog` except
  for a comment, so that patch is dropped.
- `mmc-sunxi-reset-the-controller-when-the-stop-command-fails` is adapted
  to 14dbf08fd849 ("mmc: sunxi: Report manual stop errors correctly") in
  7.3.10: a failed manual stop sets the error of the stop command, a
  successful one clears it, as in 7.3.10; the controller reset is the same.
- The text of the `stmmac-rbue` patch now names 686b5f47f8cc ("net: stmmac:
  Clear DMA errors for multi-channel interrupts"), which 7.3.10 carries. It
  clears the status, so the interrupt no longer stays asserted; this was not
  measured on the board. The patch still keeps the interrupt off, and its
  change is the same.
- 30 more patches are exported again because 7.3.9 and 7.3.10 change the
  files they touch; only their index lines and hunk positions differ.
  `savedefconfig` gives the same `a7s_defconfig`.

### Fixed

- SD card and eMMC: the driver now reads the card's response to the stop
  command that the controller sends by itself after a multi-block transfer
  (`sunxi-mmc-stop-response`). Before, an error the card reported there went
  unnoticed. A read is then repeated; after a write the kernel asks the card
  how much was written. Checked on the SD card with an error bit set by a
  test patch, not with a failing card and not on eMMC.

## [7.3.8-R1] - 2026-12-08

Release: the recipe of 7.3.7-R1 on Linux 7.3.8.

### Changed

- The kernel is Linux 7.3.8 instead of 7.3.7. No patch of the series is
  part of 7.3.8: every patch applies, and 7.3.8 changes only two files
  that our patches also change (`gpiolib.c`, `stmmac_main.c`), for other
  fixes. Two patches are exported again because 7.3.8 moves their hunks
  (`gpiolib-hog`, `stmmac-rx-refill`); their changes are the same.
  `savedefconfig` gives the same `a7s_defconfig`.

### Fixed

- README: two builds give the same `SHA256SUMS` only from the same commit,
  not just the same tree, because `MANIFEST` records the commit; it does so
  only in a git clone, not in a source archive or a `git worktree`.

## [7.3.7-R1] - 2026-12-01

Release: the recipe of 7.3.6-R1 on Linux 7.3.7, with the pstore console record
and all eight 8250 lines registered at runtime.

### Changed

- The kernel is Linux 7.3.7 instead of 7.3.6. 7.3.7 carries
  e35e360bd668 ("mmc: sunxi: fix clock and runtime PM leaks on probe
  failure"), the same change as our `mmc-sunxi-unwind-the-probe-error-paths`
  except for a label name (`error_disable_rpm`) and the wrapping of one
  call, so that patch is dropped. No other patch of the series is part of
  7.3.7. 26 patches are exported again because 7.3.7 changes their
  context (sunxi-mmc, dwc3, stmmac, btusb, gpiolib); their changes are the
  same. `gpiolib-hog` now has `cells > 1 &&` from 7.3.7 in its context.
  `savedefconfig` gives the same `a7s_defconfig`.
- etnaviv: remove() now resumes the core, turns its clocks off and marks
  it suspended (`etnaviv-remove-rpm`, new patch
  `drm-etnaviv-turn-the-core-clocks-off-on-remove`), also when user space
  keeps the device active. The patch it replaces released the clocks only
  as a side effect of undoing autosuspend.
- ramoops: the pstore console record is on (`CONFIG_PSTORE_CONSOLE=y`,
  new patch `arm64-defconfig-enable-the-pstore-console-record` in
  `a733-ramoops-a7s`), so the region also keeps the console output of the
  boot before a warm reset, not only panic and oops dumps. The text of the
  region patch is the one with the console record again.
  `CONFIG_PSTORE_RAM` stays a module.
- 8250: all `CONFIG_SERIAL_8250_NR_UARTS` lines are registered at runtime
  (`CONFIG_SERIAL_8250_RUNTIME_UARTS=8`, new series
  `defconfig-8250-runtime`), so a serial alias of 4 or more keeps its tty
  name. With UART3, UART4 and S_UART0 enabled, UART4 came up as ttyS2
  before and is ttyS4 now (tested on Linux 7.3.6 with UART4 and alias
  serial4).
- Both defconfig patches were missing here since the first import
  (470b99e).

## [7.3.6-R1] - 2026-11-24

Release: the recipe of 7.3.5-R1 on Linux 7.3.6.

### Changed

- The kernel is Linux 7.3.6 instead of 7.3.5. 7.3.6 carries Junhui Liu's
  A523 single-divider clock series (upstream f43bed1fb1dd and the three
  patches after it), the same changes as our `a523-clk-single-divider`
  patches, which no longer apply and are dropped. No other patch of the
  series is part of 7.3.6.
- 7.3.6 renames `drivers/bluetooth/btusb.c` to `btusb_main.c` (upstream
  be58267a34ae). `btusb-reset-gpio` now patches `btusb_main.c`; its change
  is the same.
- Exported again from the applied tree, because 7.3.6 changes the files
  they patch: four of the five `a733-dma` patches, two of the three `a733-dma-a7s`
  patches and the `stmmac-rx-refill` and `gpiolib-hog` patches. Only their index lines
  and, where the lines moved, the line numbers of their hunks change.
- `config/a7s_defconfig` leaves out `CONFIG_QRTR_SMD=m`: in 7.3.6
  `ATH11K_AHB` selects it, so the minimal form no longer has the line. The
  built configuration is the same.

## [7.3.5-R1] - 2026-11-23

Release: the recipe of the test build 7.3.5-T1, unchanged; its section
lists what changed since 7.3.4-R1.

## [7.3.5-T1] - 2026-11-22

Test build: the recipe of 7.3.4-R1 on Linux 7.3.5.

### Changed

- The kernel is Linux 7.3.5 instead of 7.3.4. 7.3.5 carries the etnaviv
  unbind fix (upstream a0560a12d8c1, "drm/etnaviv: Fix NULL dereference
  on unbind without PPU flop reset"), the same change as our patch
  `etnaviv-unbind-flop`, which no longer applies and is dropped. No other
  patch of the series is part of 7.3.5. The two `drm-dp-crc-stop`
  patches are exported again from the applied tree: only their index
  lines and the line numbers of their hunks change.

## [7.3.4-R1] - 2026-11-11

Release: the recipe of the test build 7.3.4-T1, unchanged; its section
lists what changed since 7.3.0-R1, with the section of 7.3.3-T1.

## [7.3.4-T1] - 2026-11-11

Test build: the recipe of 7.3.3-T1 on Linux 7.3.4.

### Changed

- The kernel is Linux 7.3.4 instead of 7.3.3. The series applies to it
  unchanged; none of its patches is part of 7.3.4. Two patches are
  exported again from the applied tree: only their index lines and, for
  btusb, the line numbers of the hunk change.
- `INSTALL.md` says to install the initramfs tool first on a system that
  so far booted without an initramfs.

## [7.3.3-T1] - 2026-11-08

Test build: the first build for Linux 7.3.3, as tarballs for distributions
that boot the board with U-Boot and extlinux, instead of RPMs.

### Added

- `INSTALL.md`: how to install the kernel on a distribution that boots
  the board with U-Boot and extlinux, and how to go back. The kernel
  tarball holds it with the release filled in.
- AppArmor beside SELinux. Only one of them starts: SELinux unless `lsm=` on
  the command line says otherwise; INSTALL.md has an example for each.

### Changed

- The kernel is Linux 7.3.3 instead of 7.3. The series applies to it
  unchanged; none of its patches is part of 7.3.1 to 7.3.3.
- The kernel is no longer packaged for one distribution. `out/` and a
  release hold the tarball `a7s-linux-mainline-<release>.tar.gz` (`Image`,
  device trees, `lib/modules/<release>/`, `config`, `System.map`,
  `INSTALL.md`) and the tarball `a7s-linux-mainline-<release>-headers.tar.gz`
  with the headers tree as `lib/modules/<release>/build/`, for modules
  outside the kernel tree. They replace `dtbs-`, `modules-` and
  `devel-<release>.tar.gz` and the loose files in `out/`. A release still
  carries `Image`, the board's device tree, `config` and `System.map` on
  their own.
- The configuration is described for a general-purpose distribution.
  `CONFIG_LSM` is the kernel's own default order for SELinux first instead
  of Fedora's.

### Removed

- The RPMs `kernel-a7s`, `kernel-a7s-common` and `kernel-a7s-devel`, with
  `rpm/kernel-a7s.spec`: no kernel-install plugin, no dnf configuration.

## [7.3.0-R1] - 2026-11-06

First release: the recipe of the test build 7.3.0-T2 with the fixes below;
the sections of T2 and T1 list what it contains.

### Fixed

- `rpmbuild` warned "File listed twice" for depmod's files (`modules.dep`,
  `modules.alias`, ...) in `kernel-a7s`: the spec removed them with a brace
  expansion, which `/bin/sh` of the builder (dash) does not know, so they
  stayed in the build root. They are removed now and listed once, as
  `%ghost`. The contents of the package do not change.
- The README and the release text said that dnf installs `kernel-a7s-common`
  with `kernel-a7s`. That holds only with a package repository; with
  downloaded files both must be named. The README now says how to install
  them and that the unsigned packages need `--nosignature` with `rpm`.

## [7.3.0-T2] - 2026-11-06

Test build.

### Fixed

- A second `kernel-a7s` could not be installed beside the first once the
  kernel-install plugin or the dnf configuration differed between them
  (file conflict): both now live in the new RPM `kernel-a7s-common`, which is
  updated and not installed beside an older one, and `kernel-a7s` holds only
  paths with the kernel release in their name. `./build.sh release` checks that.

## [7.3.0-T1] - 2026-11-05

Test build.

### Added

- Releases: a tag builds the kernel on GitHub Actions and attaches it to a
  draft release, as loose files and as the RPM `kernel-a7s` for Fedora
  (README.md, "Releases").
- The RPM `kernel-a7s-devel` with the headers, configuration,
  `Module.symvers` and build tools (built for arm64) of the kernel, in
  `/usr/src/kernels/<release>/`. With it, modules outside the kernel tree
  can be built on the board, also with DKMS.
- `config/a7s_defconfig`: the configuration of the kernel, the arm64
  defconfig of the patched tree plus what Fedora needs (SELinux as the
  default LSM, nftables, zram, pressure stall information and others),
  with the reasons in `config/kernel-config.assert`.
- `./build.sh savedefconfig` writes `config/a7s_defconfig` again, and
  `./build.sh release` makes the files of a release.

### Changed

- The build uses `config/a7s_defconfig` instead of the arm64 defconfig. The
  config stage stops when the file is not that defconfig plus the assert
  list, or when an entry of the list did not take.
- `out/` also holds `System.map-<release>` and `devel-<release>.tar.gz`, and
  `MANIFEST` names the configuration, the patches and the commit by their
  sha256 or id. `./build.sh release` stops if they are not those of the
  checkout.
- The builder image has `rpm` for `rpmbuild`.
