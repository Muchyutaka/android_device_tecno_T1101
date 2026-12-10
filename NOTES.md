# T1101 device tree notes

Generated with `aospdtgen` 1.2.1 from a `dumpyara` dump of the stock
TECNO MegaPad 11 (T1101) Android 14 firmware, then tuned for the actual hardware.

## Corrections applied to the raw aospdtgen output

- **Codename**: aospdtgen inferred `FULL-64-ARMV82` from the stock `system`
  build props. Renamed to `T1101` (device path, lunch choices, kernel defconfig,
  manifest/vendor paths, product). The stock fingerprint is kept in the
  "Stock metadata" section below.
- **Super partition** (was a hardcoded Pixel 8.5 GiB template value):
  - `BOARD_SUPER_PARTITION_SIZE := 9663676416` — from
    `MT6789_Android_scatter.xml`, `super` = `0x240000000`.
  - `BOARD_SUPER_PARTITION_GROUPS := main` with `BOARD_MAIN_SIZE := 9661579264`,
    the `main_a`/`main_b` group maximum reported by `lpdump` on the stock
    `super.img` (the stock metadata is virtual A/B).
  - Default aospdtgen group `tecno_dynamic_partitions` removed.
- **Virtual A/B OTA**: `AB_OTA_PARTITIONS` now also covers `boot`, `dtbo`,
  `vendor_boot`, `vbmeta*`; added `TARGET_OTA_ASSERT_DEVICE := T1101`.
- **AVB chain**: added `BOARD_AVB_VBMETA_SYSTEM` / `BOARD_AVB_VBMETA_VENDOR`
  settings (test keys) so vbmeta_system/vbmeta_vendor get signed.
- **Metadata partition**: `BOARD_USES_METADATA_PARTITION := true` plus
  `BOARD_ROOT_EXTRA_FOLDERS += metadata`, needed for the `/metadata` fstab
  entry and FBE.
- **Fstab**: use `fstab.mt6789` (the actual platform) instead of the identical
  stock copy `fstab.mt8781`.
- **Build fingerprint overrides**: switched from the generic
  `TECNO/TSSI/FULL-64-ARMV82` system fingerprint to the product/vendor
  `TECNO/T1101-OP/TECNO-T1101` one.
- Removed a dangling `system_dlkm.prop` reference (aospdtgen emits it even
  though this device has no `system_dlkm` partition).

## Stock metadata (source of truth)

| Item | Value |
| --- | --- |
| Device | TECNO MegaPad 11 (T1101) |
| SoC | MediaTek MT6789 |
| Android | 14 (SDK 34), VNDK 34 |
| Super size | 9663676416 (0x240000000) |
| Super group | `main_a` / `main_b`, max 9661579264 each |
| Dynamic partitions | system, system_ext, product, vendor, vendor_dlkm, odm_dlkm, tr_* |
| boot / vendor_boot | 67108864 bytes each |
| dtbo | 8388608 bytes |
| Fingerprint | TECNO/T1101-OP/TECNO-T1101:14/UP1A.231005.007/260625V1137:user/release-keys |

## Deliberate omissions / remaining work

- `tr_mi`, `tr_theme`, `tr_region`, `tr_company`, `tr_carrier`, `tr_product`,
  `tr_preload` are extra logical partitions in the stock super. They are
  Transsion-specific and their fstab entries use `nofail`, so they are not
  rebuilt; a rebuilt `super.img` simply will not contain them.
- Vendor tree is not included here. Run `./extract-files.sh` from a fresh
  dumpyara dump after placing this tree at `device/tecno/T1101` in a
  LineageOS checkout to generate `vendor/tecno/T1101`.
- Kernel source path `kernel/tecno/T1101` / `T1101_defconfig` is expected to be
  supplied by the ROM build; until then the prebuilt kernel/DTB/DTBO from the
  stock `boot.img` and `dtbo.img` are used.
- Check filesystem types against your target ROM branch: stock `system`,
  `system_ext`, `product`, `vendor` are erofs; `vendor_dlkm` and `odm_dlkm`
  are ext4. Add explicit `BOARD_*IMAGE_FILE_SYSTEM_TYPE` declarations if the
  branch defaults differ.
