<!--
SPDX-FileCopyrightText: The PerleOS Project
SPDX-License-Identifier: CC0-1.0
-->

# PerleOS update feed

The list of PerleOS builds offered by the Updater (*Settings → System → System updates*), one JSON file per device.
Branch `lineage-24.0` serves PerleOS builds based on LineageOS 24.

| Device | Codename | Feed | Release notes | Install |
|---|---|---|---|---|
| Lenovo Tab P11 Pro (TB-J706F) | `j706f` | [`j706f.json`](j706f.json) | [`j706f_changelog.md`](j706f_changelog.md) | [wiki](https://github.com/PerleOS/updates/wiki/Install-on-TB-J706F) |

PerleOS builds read their feed from
`https://raw.githubusercontent.com/PerleOS/updates/lineage-24.0/<codename>.json`,
where the codename is `ro.updater.next_device`, or `ro.lineage.device` when that is not set.
The address is set in `vendor/perleos` and built into each release, so the repository, the branch and the file names must not be renamed or moved: a released build would stop finding updates, short of installing the next one by hand.
The file is served as is, without a redirect, which the Updater requires.
For a test, the property `lineage.updater.uri` replaces the built-in address.
The Updater's "Recent changes" link opens `<codename>_changelog.md` of the same branch.

raw.githubusercontent.com sends `cache-control: max-age=300`: a change can take about five minutes to reach devices.

## Format

The format of the LineageOS Updater (`packages/apps/Updater`): a JSON list with one entry per build.

```json
[
  {
    "datetime": 1795970388,
    "files": [
      {
        "filename": "<package>.zip",
        "os_patch_level": "2026-11-01",
        "os_sdk_level": 37,
        "ota_property_files": "<value from the package metadata>",
        "sha256": "<SHA-256 of the package>",
        "size": 1234567890,
        "url": "https://<host>/<package>.zip"
      }
    ],
    "type": "unofficial",
    "version": "1.0"
  }
]
```

`datetime`, `os_patch_level`, `os_sdk_level` and `ota_property_files` are copied from `META-INF/com/android/metadata` of the package (`post-timestamp`, `post-security-patch-level`, `post-sdk-level`, `ota-property-files`).
The Updater reads only the first item of `files`.
`version` is the PerleOS version, `<major>.<minor>` (`ro.perleos.build.version` of the build); the Updater shows it as "PerleOS <version>".

**One malformed entry breaks the feed for every device.**
`datetime`, `files`, `type`, `version`, `filename`, `sha256`, `size` and `url` are required, `files` must not be empty, and `ota_property_files` must be well formed. If any of these fails, the update check fails as a whole.
Entries are therefore generated from the package with [`make-ota-feed.py`](https://github.com/PerleOS/android_vendor_perleos/blob/lineage-24.0/tools/make-ota-feed.py) of `vendor/perleos`, never written by hand.

`sha256` identifies the entry on the device and must be unique.
The Updater does not use it to check the download: the package signature is checked against the keys of the running build (`RecoverySystem.verifyPackage`, or by update_engine when the package is streamed).

The Updater lists an entry only when:

- `datetime` is later than the build date of the running system (`ro.build.date.utc`), unless `lineage.updater.allow_downgrading` is set;
- `os_sdk_level` is present and not lower than the SDK level of the running system;
- `type` equals `ro.lineage.releasetype` of the running system, ignoring case.

It sorts the entries by `datetime` itself.
An entry with a higher SDK level is listed but cannot be installed, unless `lineage.updater.allow_major_upgrades` is set; its button opens the release notes of the device (`<codename>_changelog.md`), which explain the install by hand.
Builds only read the branch of their own version, so such an entry goes in the feed of the branch that devices are leaving.

## Rules for entries

- Full A/B packages only: no incremental, data-wiping or downgrade packages.
- Release-signed packages only. A package signed with the AOSP test keys is never listed.
  A build verifies packages against its own keys, so the first release-signed build is installed by hand on a device running a test-key build.
- The `url` is HTTPS and ends with `filename`.
  The download may redirect, as long as it stays on HTTPS; the feed itself may not.
- The download host answers Range requests with `206 Partial Content`: by default the Updater streams the package and reads its payload by range.
- The newest three builds are kept.

## Withdrawing a build

Remove its entry, and keep at least one other entry that devices still accept.
At their next check, devices drop entries that are no longer in the feed and delete any download of them.
This does not happen when no entry passes the filters (an empty list `[]`, for example): devices then keep listing what they last saw.
In that case also delete the package from its host.

The same cleanup applies when an older build falls out of the newest three.

## Licence

CC0-1.0 ([`LICENSE`](LICENSE)). The packages the entries point to are not part of this repository and carry their own licences.
