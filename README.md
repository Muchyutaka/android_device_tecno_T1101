# TECNO MegaPad 11 (T1101) — LineageOS 24 device tree

Unofficial LineageOS 24 (Android 17) device tree for the TECNO MegaPad 11
(T1101, MediaTek MT6789). Structured after
[`iasnezhkov/android_device_ikko_mindone`](https://github.com/iasnezhkov/android_device_ikko_mindone)
(the same SoC) with the stock T1101 firmware as the source of hardware values.

> Work in progress. This is a structural port: build system, partition layout,
> GKI-6.18 kernel staging and proprietary-file lists are in place, but
> device-specific HAL/camera/audio tuning still needs validation on hardware.

## Build

```sh
mkdir lineage && cd lineage
repo init -u https://github.com/LineageOS/android.git -b lineage-24.0
git clone https://github.com/Muchyutaka/android_device_tecno_T1101.git -b lineage-24.0 device/tecno/T1101
mkdir -p .repo/local_manifests
cp device/tecno/T1101/docs/local_manifest.xml .repo/local_manifests/t1101.xml
repo sync -c -j8

# proprietary blobs (requires a dumpyara dump of stock T1101)
./device/tecno/T1101/extract-files.py /path/to/dump

# stage the 6.18 kernel set from the kernel workflow into device/tecno/T1101/kernel/
source build/envsetup.sh
breakfast T1101
mka bacon
```

See `kernel/README.md` for the expected kernel staging layout and `NOTES.md`
for the hardware values and known gaps.
