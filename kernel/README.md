# GKI 6.18 kernel staging area

This directory holds the output of the `android_kernel_tecno_T1101` GitHub
Actions workflow (branch `lineage-24.0`). Until it is populated, BoardConfig.mk
falls back to the stock 5.10 kernel in `../prebuilts/`.

Expected layout:

```
kernel/
  Image.gz                         core GKI kernel image
  dtbo.img                         DTBO for this board
  dtb/t1101.dtb                    exactly one DTB (concatenating more than one breaks boot)
  modules/*.ko                     vendor modules built against the pinned 6.18 GKI
  modules.load                     vendor_dlkm module list
  modules.load.ramdisk             first-stage vendor_boot module list
  modules.load.recovery            recovery module list
  modules.load.system              Google-signed GKI modules for system_dlkm
  system_dlkm/flatten/lib/modules/ GKI system modules
```

Keep the core GKI image, system_dlkm modules and device modules from the same
reviewed workflow run. Do not commit proprietary blobs here.
