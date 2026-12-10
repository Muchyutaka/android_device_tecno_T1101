# T1101 LineageOS 24 notes

## Branch purpose

`lineage-24.0` targets LineageOS 24 / Android 17 (64-bit only), structured after
the MT6789 `iasnezhkov/android_device_ikko_mindone` reference tree. Values that
describe T1101 hardware come from the stock TECNO firmware (scatter file,
`super.img` metadata, fstab and build props); software patterns come from the
reference tree.

## Hardware values (stock T1101)

| Item | Value |
| --- | --- |
| Device / model | TECNO MegaPad 11, `TECNO T1101` |
| SoC | MediaTek MT6789 |
| Stock Android | 14 (SDK 34) |
| Super size | 9663676416 (`0x240000000`) |
| Super groups | `main_a` / `main_b`, max 9661579264 each (virtual A/B) |
| boot / vendor_boot | 67108864 bytes |
| DTBO | 8388608 bytes |
| Stock fingerprint | `TECNO/T1101-OP/TECNO-T1101:14/UP1A.231005.007/260625V1137:user/release-keys` |

## LOS24-specific changes vs. the `main` branch

- `core_64_bit_only.mk`; 32-bit ABI declarations removed.
- `BOARD_USES_GENERIC_KERNEL_IMAGE`, recovery resources moved to vendor_boot,
  `BOARD_SYSTEM_DLKMIMAGE` and staged GKI module lists.
- `system_dlkm` added to the super group, OTA list, AVB chain and fstab.
- Filesystem types follow the reference tree (ext4 system/product/system_ext,
  erofs vendor/odm_dlkm, ext4 vendor_dlkm) and `BOARD_EROFS_COMPRESSOR := lz4hc`.
- AVB key path is overridable via `AVB_CUSTOM_KEY_PATH`; `--flags 3` only when
  `WITH_AVB != true`.
- `lineage.dependencies` and `docs/local_manifest.xml` pull
  `hardware/mediatek` and `device/mediatek/sepolicy_vndr` at `lineage-24.0`.
- `Android.bp` imports the `hardware/mediatek` soong namespace.

## Known gaps

- Kernel: only the stock 5.10 prebuilt is usable until the 6.18 GKI set is
  staged into `kernel/`. That set is built by the GitHub Actions workflow in
  `Muchyutaka/android_kernel_tecno_T1101`.
- Vendor tree must be generated from a stock dump; `proprietary-files.txt`
  comes from the Android 14 dump and may need branch-specific adjustments.
- MindOne-specific HALs, codec2, camera, audio and sepolicy fixups from the
  reference tree are intentionally not copied; T1101 needs its own equivalents.
- The stock super's `tr_*` Transsion logical partitions are not rebuilt.
