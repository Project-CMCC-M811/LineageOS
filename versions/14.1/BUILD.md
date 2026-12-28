<!-- source-language: zh-CN -->
[English](BUILD.en.md) · [14.1 状态](README.md) · [版本锁定](sources.json)

# M811 · LineageOS 14.1 构建说明

**UNOFFICIAL · Experimental · LT7423 v1 曾严重发热。禁止刷写，保持断电。** 本页供离线复核。请先核对各仓固定版本，以下假设已有合法取得的完整源码与输入。此版本未完成整套系统验证。OpenAI Codex 整理。

## 1. 准备工作区

使用隔离的 Linux x86-64 环境、普通用户、区分大小写的文件系统和不含空格的绝对路径。需要 Git、Repo、Git LFS、GNU Make、宿主 C/C++ 与 32 位兼容库、Python 3、e2fsprogs、JDK 8 和 Python 2.7。仅在隔离环境使用旧工具。不要引入密钥、代理信息或旧输出。

- `PINS` 是固定版本的 android_local_manifests 检出。全新 `PLATFORM` 使用 cm-14.1.xml 和 m811-14.1.xml，保留 557 个平台项目、3 个设备项目、5 个链接与 1 个复制映射。核对工作区干净、版本一致、四个 WebView APK 为真实 LFS 内容。不要跟随 Mesa 的 Wine 绝对链接复制系统目录。
- `TOOLS_CHECKOUT` 独立于平台，按 host-tools.json 准备 AOSP 主机工具。不要对同一路径重复同步。自备有权使用的 M811_01.50.00RPS 原厂 Boot 和稀疏 System，分别设为 `BOOT_IMG` 和 `SYSTEM_IMG`。下列命令在新的 Bash 会话执行一次。必须使用空的目标路径，提取的 14 份输入不可分发。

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

机型树已包含 USB 附件声明、平台软件编解码配置和启动早期的 600 MHz 限频请求。默认构建不包含 [Wi-Fi 试验](https://github.com/Project-CMCC-M811/android_device_cmcc_m811/blob/26af6b833aa8b8fb876bfc79b7baea3de29e1dcb/wifi/README.md)所需的模块、服务和原厂配套。

如需复现短测中的 RGB 行跨度修正，请在同一会话、全新源码树中执行下列命令一次。它会修改一个受 Git 跟踪的平台文件。编译未修改的对照组时跳过这一段。

```bash
display=hardware/qcom/display-caf/msm8974
patch="$PLATFORM/device/cmcc/m811/patches/legacy-stride.patch"
test "$(git -C "$display" rev-parse HEAD)" = 966a222f0a09e69bbdd730ad847bfe1f78fce68a
test -z "$(git -C "$display" status --porcelain)"
git -C "$display" apply --check "$patch"
git -C "$display" apply "$patch"
git -C "$display" diff --check
```

## 2. 在同一会话试编

将 `JDK8` 设为 JDK 8 根目录，`LEGACY_BIN` 指向提供 python 2.7 命令的专用目录，`TMPDIR` 指向个人可写的独立临时目录。不要全局替换 Python。构建参数沿用背光修订版的 P1d 附加配置和 P1f 图形设置。严禁使用曾引发启动循环的 P1g 组合。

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

## 3. 验证边界

输出在 `out/target/product/m811`。检查 Boot 不超过 16 MiB，System 展开后不超过 800 MiB，内核与 44 个模块版本匹配，核对文件系统、SELinux 标签和 Recovery 更新行为。旧打包工具曾出现 ext4 位图尾部问题。构建命令成功不代表镜像可用。保留失败记录并隔离输出。未验证充电和温控，内核命令行仍含 `selinux=0`。不提供安装步骤。

## 4. 早期拆分版本的离线检查

2026-12-26 使用产品 6081c3a、清单 122d381 和内核 d88c3f12 编译。原始 System 展开后用 e2fsck -fn 只读检查，返回 4，inode 位图尾部未填充。若复现此错误，保留原件并停用。不要在原件上自动修复。

核验时在临时目录单独编译了主机 make_ext4fs。针对该版本 system/extras/ext4_utils/allocate.c，在分配 inode 位图后，将每组有效位之后至块末的未用位设为 1。只适用于确认每组 inode 数为 8 的倍数且不超过位图容量的情况。用同一份 System 目录与 system_image_info.txt 分别运行原工具和修订工具。原工具输出与构建原件一致。展开对照后只有 7 个块组共 22,260 个字节从 00 变为 ff。修正版只读检查返回 0。若出现其他差异，应停止并调查原因。

仅验证了上述旧配套的结构。当前内核版本号不同，必须重新核对模块。未证明安全启动、温度保护或稳定运行。
