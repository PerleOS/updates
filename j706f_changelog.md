<!--
SPDX-FileCopyrightText: The PerleOS Project
SPDX-License-Identifier: CC0-1.0
-->

# PerleOS for the Lenovo Tab P11 Pro (TB-J706F): release notes

Builds of the LineageOS 24 (Android 17) line, newest first.
Packages: <https://gitlab.com/ThePackrats/perleos-builds/-/packages>.
Install guide: <https://github.com/PerleOS/updates/wiki/Install-on-TB-J706F>.

## 1.0 (2026-12-01)

First release: `perleos-1.0-20261201-UNOFFICIAL-j706f.zip`, SHA-256 `3ca19b7eb6ad2dad17e306f003bd8415bdc1f4c4d254072487f52575c831db6a`.

- **Base:** LineageOS 24 (Android 17), security patch level 2026-11-01. `user` build, SELinux enforcing, signed with the PerleOS release keys.
- **Kernel:** Linux 4.14, built from source with the LineageOS 24 toolchain.
- **Vendor:** Lenovo and Qualcomm proprietary files and firmware of S620150 (vendor security patch level 2021-12-05), which the tablet must run on both slots.
- **Apps:** microG 0.3.18 and F-Droid 2.0.3 built in; no Google apps.
- **Works:** Wi-Fi (WPA2 and WPA3), Bluetooth, stereo speakers, camera and flashlight, pen with pressure and buttons, fingerprint, keyboard cover and its touchpad, auto-rotation, suspend, the update check in *System updates*.
- **Install:** by hand, with Format data, following the install guide. Later releases arrive through *System updates*.
- **Not tested:** the install from stock, an update through *System updates* or to slot A, voice calls over Bluetooth, the Sony DualSense controller, braille displays. Apps that require Play Integrity may refuse to run.

## Moving to a new Android version

The Updater lists a build of a newer Android version but does not install it: a new version is installed by hand from the recovery; the steps will be given here when such a release exists.
