# GKI 6.18 kernel staging area

This directory holds kernel artifacts for the T1101 LOS24 build.

## What's staged now (from stock ROM)
- `dtb/t1101.dtb` - extracted from stock `vendor_boot/dtb.img` (stock 5.10 DTB blob)
- `dtbo.img` - stock DTBO
- `modules.load*` - module lists taken from the stock T1101 dump (5.10 names; use as reference)

These stock blobs let the device tree point at T1101-specific artifacts, but they are
**not** a 6.18 GKI DTB/module set.

## What the 6.18 kernel workflow should provide
The `Muchyutaka/android_kernel_tecno_T1101` Actions workflow builds the MT6789 6.18
GKI-based kernel (forked from the MindOne port). When a build succeeds, replace the
staged files with its outputs:

```
kernel/
  Image.gz                         core GKI kernel image (from workflow)
  dtbo.img                         DTBO for this board
  dtb/t1101.dtb                    exactly one DTB (concatenating more than one breaks boot)
  modules/*.ko                     vendor modules built against the pinned 6.18 GKI
  modules.load                     vendor_dlkm module list
  modules.load.ramdisk             first-stage vendor_boot module list
  modules.load.recovery            recovery module list
  modules.load.system              Google-signed GKI modules for system_dlkm
  system_dlkm/flatten/lib/modules/ GKI system modules
```

## Caveat (important)
T1101 and MindOne share MT6789 but differ in board peripherals (touch/panels/camera/sensors).
The kernel source is currently the MindOne port; T1101-specific 6.18 DTB and vendor
drivers still need to be ported from the T1101 stock `vendor_boot`/vendor modules
(see the kernel repo `docs/PORTING.md`). Stock ROM files provide blobs/module lists,
not 6.18 driver source.
