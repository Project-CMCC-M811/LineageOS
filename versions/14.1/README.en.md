<!-- source-language: zh-CN -->
[简体中文](README.md) · [Project-CMCC-M811](https://github.com/Project-CMCC-M811) · [All versions](../../README.en.md)

# LineageOS 14.1 · Android 7.1.2

**UNOFFICIAL · Experimental · Source only. No installable package. Do not flash. Keep the test device powered off.**

One CMCC M811 (LT7423 V1, MSM8926) became very hot near the camera during ordinary home screen use. The cause is unknown. Thermal protection and charging safety remain unverified. Other hardware revisions are untested.

## Which build reached the home screen?

| Stage | Evidence |
|---|---|
| Original device build | Booted from internal storage, completed setup and reached the home screen. |
| P2 component trials | The same unit ran incremental updates on the original build. The observations below apply only to that combination. |
| First build after the split | The offline build finished. The original System image failed its filesystem check. Only a separate repack passed the read-only check. [Failure analysis](BUILD.en.md) |
| Current pinned revisions | Source and build notes only. A full build and device validation are pending. Wi-Fi requires separate integration. |

## Device observations

| Area | Observations |
|---|---|
| UI and input | Touch and vibration worked. The power button sometimes failed. The lock screen went black and stopped responding. It returned on its own with the wallpaper missing. The cause is unknown. |
| Display | RGB stride correction cleared distortion in dialogs, Settings lists and the lock transition. The boot animation and wallpaper sometimes showed inverted colors. After wake the wallpaper could turn black while icons remained visible. Brightness control remains unverified. |
| USB | Declaring accessory support restored Developer options and the USB service. ADB authorization worked. USB host mode is untested. |
| Wi-Fi | Scanning, joining a 2.4 GHz access point and web browsing worked. Android still reported no internet access. |
| Media | Android listed H.264 and AAC software decoders. Live video kept buffering. Playback, audio output and hardware decoding remain unverified. |
| Battery and charging | Battery percentage and USB charging indicators appeared. A shared 600 MHz CPU ceiling was used for short trials. Thermal protection, charging safety and sustained use remain unverified. |
| Other hardware | Calls, mobile data, Bluetooth and camera remain unverified. |
| Security and recovery | The kernel command line includes `selinux=0`. Effective security state and a full restore remain unverified. |

## Lock screen and playback investigation

| Observation | Evidence so far |
|---|---|
| “Android is starting…” with a progress bar | Observed on the first unlock after a cold boot. Android’s temporary home activity, `FallbackHome`, can show the same message after about two seconds while waiting for the launcher. The message alone cannot establish that a reboot occurred. |
| Wallpaper missing after the lock screen returned | SystemUI can draw its own backdrop or request the system wallpaper. The active path during the incident is unknown. A redraw candidate compiled and passed host simulations. It has not been installed. |
| Live video keeps buffering | A computer decoded all 90 frames of a six-second silent H.264 control clip at 320×180 and 15 fps. Playback on the phone remains untested. The cause of buffering is unknown. |

HanChen reported the device observations. OpenAI Codex reviewed the system resources and source code. Ten simulated checks covering power, backlight and lock screen state passed. It remains unclear whether the blackout, missing wallpaper and buffering are related.

## Working with the source

The [build notes](BUILD.en.md) cover host requirements, local stock inputs and offline checks. Use [sources.json](sources.json) to locate the [pinned manifests](https://github.com/Project-CMCC-M811/android_local_manifests/tree/fe2d609063d0966f39bc7c8d49f1ceb20a403d6b), then follow their device, kernel and extractor revisions. No stock files or installation steps are provided.

Remove device identifiers and personal information before [reporting system issues](https://github.com/Project-CMCC-M811/LineageOS/issues). Omit raw logs and firmware.
