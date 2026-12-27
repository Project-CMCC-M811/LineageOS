<!-- source-language: zh-CN -->
[简体中文](README.md) · [Project-CMCC-M811](https://github.com/Project-CMCC-M811) · [All versions](../../README.en.md)

# LineageOS 14.1 · Android 7.1.2

**UNOFFICIAL · Experimental · Source only. No installable package. Do not flash. Keep the test device powered off.**

One CMCC M811 (LT7423 V1, MSM8926) became very hot near the camera during ordinary home screen use. The cause is unknown. Thermal protection and charging safety remain unverified. Other hardware revisions are untested.

## Which build reached the home screen?

| Stage | Evidence |
|---|---|
| Before the repository split | Booted from internal storage, completed setup and reached the home screen. The device observations below apply only to this build and unit. |
| First build after the split | The offline build finished. The original System image failed its filesystem check. Only a separate repack passed the read-only check. [Failure analysis](BUILD.en.md) |
| Current pinned revisions | All five repositories can be cloned anonymously. A full build and device testing are pending. |

## Device observations

| Area | Observations |
|---|---|
| UI and input | Home screen and notification shade scrolled smoothly. Touch was accurate and vibration worked. The power button sometimes failed. An app stopped unexpectedly. |
| Display | Three sleep and wake cycles succeeded. Boot completion set the backlight to 102/255 once. Brightness control was unavailable. A green tint appeared on first boot. Dialogs and lists showed distortion, with occasional visual glitches. |
| Battery and charging | Battery percentage and USB charging indicators appeared. Thermal protection, charging safety and standby power use are unverified. |
| Connectivity and media | No Wi-Fi settings or camera app were found. Calls, mobile data, Bluetooth, camera and audio remain unconfirmed. |
| Security and recovery | The kernel command line includes `selinux=0`. Effective security state and a full restore remain unverified. |

## Working with the source

The [build notes](BUILD.en.md) cover host requirements, local stock inputs and offline checks. Use [sources.json](sources.json) to locate the [pinned manifests](https://github.com/Project-CMCC-M811/android_local_manifests/tree/ff4bdb186fe9c51b2ab1e2d99a7fe277ea73e92f), then follow their device, kernel and extractor revisions. No stock files or installation steps are provided.

Remove device identifiers and personal information before [reporting system issues](https://github.com/Project-CMCC-M811/LineageOS/issues). Omit raw logs and firmware.
