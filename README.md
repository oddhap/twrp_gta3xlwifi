# TWRP for Samsung Galaxy Tab A 10.1 (2019) Wi-Fi — SM-T510 / gta3xlwifi

Native ARM64 **TWRP 3.7.1_12** recovery images for the **SM-T510** (`gta3xlwifi`)
**only**. They do not work on the SM-T515 (LTE) or other models.

Each LineageOS version needs its own TWRP build. Pick the one for the ROM you
install or already run:

## Which TWRP for which ROM

| ROM | TWRP to use | Download |
|---|---|---|
| **LineageOS 21** (Android 14), release 2026-11-28 and newer | **TWRP 2026-11-28** (recommended) | [twrp-3.7.1_12-los21-20261128](https://github.com/oddhap/twrp_gta3xlwifi/releases/tag/twrp-3.7.1_12-los21-20261128) |
| **LineageOS 24** (Android 17) | **TWRP 2026-11-21** (required) | [twrp-3.7.1_12-los24-20261121](https://github.com/oddhap/twrp_gta3xlwifi/releases/tag/twrp-3.7.1_12-los24-20261121) |
| LineageOS 21, releases up to 2026-11-27 | TWRP 2026-10-15 (older; 2026-11-28 also works) | [twrp-3.7.1_12-los21-20261015](https://github.com/oddhap/twrp_gta3xlwifi/releases/tag/twrp-3.7.1_12-los21-20261015) |

- **LineageOS 24 accepts only TWRP 2026-11-21.** Its installer checks the exact
  recovery image and header before writing anything and stops with "Recovery
  identity or OS/SPL preflight failed" (or "Unrecognized recovery") on any other
  TWRP, including the LineageOS 21 TWRP 2026-11-28. The tablet is left unchanged.
- **LineageOS 21** does not block an unknown TWRP, but use the LineageOS 21
  TWRP: the LineageOS 24 TWRP carries an Android 17 header and was built and
  tested for Android 17 encryption only.
- **Switching between LineageOS 21 and 24** needs the matching TWRP *and* a
  **Format Data** (encryption keys are not compatible across the two Android
  versions). Back up your data first.

ROM downloads and full installation guides:

- LineageOS 21: [oddhap/lineageos21_gta3xlwifi releases](https://github.com/oddhap/lineageos21_gta3xlwifi/releases)
- LineageOS 24: [oddhap/android_build_samsung_gta3xlwifi releases](https://github.com/oddhap/android_build_samsung_gta3xlwifi/releases)
  (the 2026-11-21 alpha release has the install guide; newer builds arrive through the built-in Updater)

## What each release contains

| File | Purpose |
|---|---|
| `twrp-3.7.1_12-gta3xlwifi-arm64-<date>.img` | Recovery image, for **Install Image** in TWRP or Heimdall |
| `twrp-3.7.1_12-gta3xlwifi-arm64-<date>-ap.tar` | Odin **AP** archive: the same `recovery.img` plus `vbmeta.img` (= `vbmeta-disabled.img`) |
| `vbmeta-disabled.img` | vbmeta for Heimdall; disables AVB verification, **not** storage encryption |
| `SHA256SUMS` | Checksums |

The files are byte-identical copies of the assets published with the ROM
releases linked in each release note.

## Installation

Verify the checksums before flashing (`sha256sum -c SHA256SUMS` on Linux,
`shasum -a 256 -c SHA256SUMS` on macOS). Bootloader unlocking erases data and
custom firmware can trip Knox. Keep **Re-Partition disabled**.

### From an existing TWRP

1. Copy the `.img` to the tablet (microSD, USB OTG or `adb push`).
2. **Install → Install Image →** select the image **→ Recovery**.
3. **Reboot → Recovery**. The updated builds show a **blue** accent colour.

Replacing TWRP this way does not need Format Data. (Moving to a different
LineageOS version does; see above.)

### From stock firmware with Odin

1. Start from **T510XXU5CWA1 / T510OXM5CVG2** firmware. Unlock the bootloader,
   boot stock once, connect to the Internet and confirm that OEM unlocking stays enabled.
2. In Download Mode, put the `-ap.tar` in Odin's **AP** field. Disable
   **Auto Reboot** and **Re-Partition**, then start.
3. Boot directly into recovery so stock does not replace it: keep USB connected,
   hold **Power + Volume Down** until the screen turns black, switch to
   **Power + Volume Up**, release Power at the logo and keep holding Volume Up
   until TWRP appears.

### With Heimdall

```sh
heimdall flash --RECOVERY twrp-3.7.1_12-gta3xlwifi-arm64-<date>.img --VBMETA vbmeta-disabled.img --no-reboot
```

Then boot into recovery with the key sequence above.

## Checksums

| Release | File | Size (bytes) | SHA-256 |
|---|---|---:|---|
| LOS21 2026-11-28 | `twrp-3.7.1_12-gta3xlwifi-arm64-20261128.img` | 40273936 | `947d409b9ffb819ab9920f5e5d468ba156c236dfc3a645020c1825ad1f7c9649` |
| LOS21 2026-11-28 | `twrp-3.7.1_12-gta3xlwifi-arm64-20261128-ap.tar` | 40284160 | `99db5ccac26a70af22e9722ac052394a37035b4102785d41606c4a8bacc22882` |
| LOS24 2026-11-21 | `twrp-3.7.1_12-gta3xlwifi-arm64-20261121.img` | 40271888 | `212844243908f6459654086b2089538cb2ce5ac7bc6d8816fbaadb67a7c46488` |
| LOS24 2026-11-21 | `twrp-3.7.1_12-gta3xlwifi-arm64-20261121-ap.tar` | 40284160 | `f4d39fb5d1db51b29f0f7aa33cceb0df99617d31f0891035bd10d8e1dbf5ee26` |
| LOS21 2026-10-15 | `twrp-3.7.1_12-gta3xlwifi-arm64-20261015.img` | 40275984 | `10c2c2ee77ee593ace840a12fb90145809e4521942b681bcee6e9c3b364370ed` |
| LOS21 2026-10-15 | `twrp-3.7.1_12-gta3xlwifi-arm64-20261015-ap.tar` | 40284160 | `05232acf2e1386a9ef61833cfc6c3a2653abf6d61cd7f7522cf7fb902effa9a0` |
| all | `vbmeta-disabled.img` | 4096 | `3e679bb0b8b2e6fb5d94d8316846b7459eead2209cee8f038cbbdda8c6483750` |

The same list is in [SHA256SUMS](SHA256SUMS).

**Reading back the recovery partition:** the recovery partition is
47 185 920 bytes, larger than the image. A full partition dump is the image
followed by zero bytes, so its hash differs. For example, a dump of the
LineageOS 24 TWRP 2026-11-21 has SHA-256
`33875693066aeb5e9f27bc2d469c3052b438552395cb476ed0d8340348765f05`. Compare only
the first *size* bytes with the table above.

## Differences between the builds

- **2026-10-15 (LineageOS 21):** native ARM64 TWRP with working PIN unlock and
  automatic PIN-free decryption of file-based encryption.
- **2026-11-28 (LineageOS 21):** the 2026-10-15 build with corrected colours
  (blue accent instead of amber; red/blue were swapped). Only the display library
  changed.
- **2026-11-21 (LineageOS 24):** Android 17 / 2026-11 OS version and patch level
  in the boot header so it can unlock Android 17 encryption; later monthly
  security updates still decrypt `/data` without a new TWRP; the old `/product`
  partition is no longer listed (GApps installers install into system, as
  Android 17 expects); corrected blue accent colour.

## Source

- Device tree: [oddhap/android_device_samsung_gta3xlwifi_twrp](https://github.com/oddhap/android_device_samsung_gta3xlwifi_twrp)
- Build integration, patches and validation tools: [oddhap/android_build_samsung_gta3xlwifi](https://github.com/oddhap/android_build_samsung_gta3xlwifi)

Unofficial builds, provided as-is without warranty. Keep a backup outside the
tablet before flashing anything.
