<!-- source-language: zh-CN -->
[简体中文](BUILD.md) · [14.1 status](README.en.md) · [Source pins](sources.json)

# M811 · LineageOS 14.1 build notes

**UNOFFICIAL · Experimental · Severe heat on LT7423 v1. Do not flash. Keep the device powered off.** These notes are for offline review. Check the pinned revisions before building. The steps assume authorized, complete local sources and inputs. This revision has not completed full system validation. Prepared by OpenAI Codex.

## 1. Prepare the workspace

Use an isolated x86-64 Linux environment, a regular user, a case-sensitive filesystem and absolute paths without spaces. Requirements include Git, Repo, Git LFS, GNU Make, host C/C++ and 32-bit compatibility libraries, Python 3, e2fsprogs, JDK 8 and Python 2.7. Isolate legacy tools. Keep keys, proxy information and old outputs out of the workspace.

- Set `PINS` to the pinned android_local_manifests checkout. Use cm-14.1.xml and m811-14.1.xml in a fresh `PLATFORM`. Preserve the 557 platform projects, three device projects, five link mappings and one copy mapping. Check for clean, matching revisions and four actual WebView APKs from LFS. Never follow the Mesa Wine link when copying host directories.
- Use a separate `TOOLS_CHECKOUT` for the AOSP tools specified in host-tools.json. Avoid overlapping sync paths. Provide authorized M811_01.50.00RPS stock Boot and sparse System images as `BOOT_IMG` and `SYSTEM_IMG`. Run the following once in a fresh Bash session with unused destinations. Keep all 14 extracted inputs local.

```bash
set -euo pipefail
test "$(git -C "$PINS" rev-parse HEAD)" = fe2d609063d0966f39bc7c8d49f1ceb20a403d6b
test "$(git -C "$PLATFORM/device/cmcc/m811" rev-parse HEAD)" = 26af6b833aa8b8fb876bfc79b7baea3de29e1dcb
test "$(git -C "$PLATFORM/kernel/cmcc/m811" rev-parse HEAD)" = acbf1ab34d8e05739963e373f3df0db478690aa4
test "$(git -C "$PLATFORM/vendor/cmcc/m811" rev-parse HEAD)" = b2716ef93324527978e8f1f8cdffda5c4cc9f145
python3 -B "$PINS/scripts/host_tools.py" "$PLATFORM" --source "$TOOLS_CHECKOUT"
python3 -B "$PINS/scripts/host_tools.py" "$PLATFORM"
cd "$PLATFORM"
inputs="$(dirname "$PWD")/m811-build-inputs"
python3 -B vendor/cmcc/m811/scripts/prepare.py "$BOOT_IMG" "$SYSTEM_IMG" "$inputs"
```

The device tree includes USB accessory support, platform software codec declarations and an early 600 MHz CPU ceiling request. Wi-Fi remains a [separate experiment](https://github.com/Project-CMCC-M811/android_device_cmcc_m811/blob/26af6b833aa8b8fb876bfc79b7baea3de29e1dcb/wifi/README.en.md). The default build omits its module, services and stock dependencies.

To include the RGB stride correction from the trial, run this block once in the same shell on a fresh tree. It changes one tracked platform file. Skip this block for the unpatched control build.

```bash
display=hardware/qcom/display-caf/msm8974
patch="$PLATFORM/device/cmcc/m811/patches/legacy-stride.patch"
test "$(git -C "$display" rev-parse HEAD)" = 966a222f0a09e69bbdd730ad847bfe1f78fce68a
test -z "$(git -C "$display" status --porcelain)"
git -C "$display" apply --check "$patch"
git -C "$display" apply "$patch"
git -C "$display" diff --check
```

## 2. Trial build in the same shell

Set `JDK8` to the JDK 8 root, `LEGACY_BIN` to a private directory providing python 2.7, and `TMPDIR` to an isolated writable temporary directory. Keep the system Python unchanged. Use the backlight revision's P1d fragment and P1f graphics settings. Avoid the P1g combination that caused a boot loop.

```bash
test ! -e "$PWD/out" && test ! -L "$PWD/out" || exit 1
export JAVA_HOME="$JDK8" ANDROID_JAVA_HOME="$JDK8"
export PATH="$LEGACY_BIN:$JAVA_HOME/bin:/usr/local/bin:/usr/bin:/bin"
test "$(python -c 'import sys; print(sys.version_info[0])')" = 2
test "$(python -c 'import sys; print(sys.version_info[1])')" = 7
export LC_ALL=C PYTHONDONTWRITEBYTECODE=1
export TARGET_PRODUCT=lineage_m811 TARGET_BUILD_VARIANT=userdebug
export TARGET_BUILD_TYPE=release CM_BUILD=m811
export TARGET_KERNEL_ADDITIONAL_CONFIG=m811_p1d.config
export OUT_DIR="$PWD/out" NINJA_ARGS="-k 1 -j3"
export BUILD_NUMBER="m811-dev-$(date +%Y%m%d)"
export KBUILD_BUILD_USER=m811 KBUILD_BUILD_HOST=offline
export JACK_SERVER=false JACK_REPOSITORY="$PWD/prebuilts/sdk/tools/jacks"
export JACK_MAIN_COMMAND="java -Djava.io.tmpdir=$TMPDIR -Dfile.encoding=UTF-8 -XX:+TieredCompilation -XX:ActiveProcessorCount=4 -Xmx3584m"
make -j4 systemimage bootimage
```

## 3. Validation limits

Outputs are in `out/target/product/m811`. Check the 16 MiB Boot limit, the 800 MiB expanded System limit, kernel matching for all 44 modules, filesystem consistency, SELinux labels and Recovery update behavior. Old packaging tools have produced incorrect ext4 bitmap padding. A successful command cannot establish image suitability. Preserve failures and isolate outputs. Charging and thermal behavior remain unverified. The kernel command line still includes `selinux=0`. No installation instructions are offered.

## 4. Offline checks on the earlier split revision

The 2026-12-26 trial used product 6081c3a, manifest 122d381 and kernel d88c3f12. Read-only e2fsck -fn returned 4 on the expanded original System because inode bitmap padding was unset. If this occurs, preserve the original and stop using it. Do not auto-repair it in place.

The trial built a separate host make_ext4fs in a temporary directory. In system/extras/ext4_utils/allocate.c, the local change set unused bits after each inode bitmap's valid range to 1 through the end of the block. This assumes an inode count per group divisible by eight and within bitmap capacity. Both packers used the same staged System tree and system_image_info.txt. The unchanged packer matched the original. After expansion, exactly 22,260 bytes changed from 00 to ff across seven block groups. The corrected image returned 0 on the read-only check. Stop and investigate any other difference.

These structural checks apply only to that earlier pair. Recheck every module for the new kernel release. Safe boot, thermal protection and stable operation remain unverified.
