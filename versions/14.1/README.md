<!-- source-language: zh-CN -->
[English](README.en.md) · [Project-CMCC-M811](https://github.com/Project-CMCC-M811)

# LineageOS 14.1 · Android 7.1.2

[返回产品页](../../README.md) · **UNOFFICIAL · Experimental · 严重温升未查明，保持断电，请勿刷写。**

## 一台 LT7423 v1（MSM8926）的历史实测

- 从内置存储启动，完成首次设置并进入桌面，触摸可用。启动完成时将背光设为 102/255 一次，仍不能调光。
- 曾完成三轮熄屏唤醒。冷启动偶有色偏，局部画面仍有畸变，电源键偶发失效。
- 充电、温控、待机、通话、移动数据、Wi-Fi、蓝牙、相机及音频均未通过可靠性验证。内核命令行含 `selinux=0`，实际安全状态待核查。

## 本地源码候选

[固定清单](sources.json)指定 `android_local_manifests` 的提交和两份 XML。按其中的组件版本查看 `vendor/cmcc/m811/README.md`，仅在本机提取有权使用的原厂输入。构建目标为 `lineage_m811-userdebug`，内核配置为 `m811_experimental_defconfig` 和 `m811_p1d.config`。

上述实测来自拆分前的系统。早期拆分版本完成过一次离线编译。原始 System 文件系统有误，独立重打包后才通过只读检查。当前清单组合未完成全量编译或实机验证。没有镜像或安装步骤。

[构建说明](BUILD.md) · [公开后对应的清单版本](https://github.com/Project-CMCC-M811/android_local_manifests/tree/ff4bdb186fe9c51b2ab1e2d99a7fe277ea73e92f)
