<!-- source-language: zh-CN -->
[简体中文](README.md) · [Project-CMCC-M811](https://github.com/Project-CMCC-M811)

# LineageOS 14.1 · Android 7.1.2

[Product overview](../../README.en.md) · **UNOFFICIAL · Experimental · Severe heat remains unexplained. Keep the device powered off. Do not flash.**

## Earlier tests on one LT7423 v1 unit (MSM8926)

- Booted from internal storage, completed setup and reached the home screen with working touch. The boot completion hook set the backlight to 102/255 once. Brightness adjustment remains unavailable.
- Three screen sleep and wake cycles succeeded. Occasional cold-boot tint, localized distortion and intermittent power button failure remain.
- Charging, thermal control, standby, calls, mobile data, Wi-Fi, Bluetooth, camera and audio have not passed reliability testing. The kernel command line includes `selinux=0`. The effective security state needs verification.

## Local source candidate

The [source pins](sources.json) identify an `android_local_manifests` commit and two XML files. Use the matched `vendor/cmcc/m811/README.en.md` to extract authorized stock inputs locally. The target is `lineage_m811-userdebug` with `m811_experimental_defconfig` and `m811_p1d.config`.

These device observations predate the split. An earlier split revision built once offline. The original System failed its filesystem check. Only a separate repack passed the read-only check. The currently pinned set has not completed a full build or device testing. No images or installation steps are offered.

[Build notes](BUILD.en.md) · [Pinned manifests after publication](https://github.com/Project-CMCC-M811/android_local_manifests/tree/ff4bdb186fe9c51b2ab1e2d99a7fe277ea73e92f)
