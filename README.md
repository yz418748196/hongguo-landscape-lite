# 红果短剧平板横屏轻量版

这是基于 [KEJIYUNB/hongguo](https://github.com/KEJIYUNB/hongguo) 模块 1.0.1 的社区定制版，适用于红果短剧 Google Play 版 **7.3.1.32（73132）**。

- 平板横屏播放时收起选集、画质、倍速和清屏底栏。
- 手动暂停时恢复底栏。切集时通过分页回调处理控件，减少播放期间的界面检查。

## 安装

1. 在 [Releases](https://github.com/yz418748196/hongguo-landscape-lite/releases) 下载模块 APK 并安装。
2. 在支持 libxposed API 102 的 LSPosed 中启用模块，勾选红果短剧 Google Play 版（`com.phoenix.read.oversea.gp`）。
3. 强停并重开红果，开启模块总开关、选集相关功能和暂停后恢复所有控件。

从本定制系列的旧版可以覆盖安装。作者原版模块的签名不同，如有安装，先卸载原版模块再安装定制版。

## 构建与许可证

在 [Release](https://github.com/yz418748196/hongguo-landscape-lite/releases/tag/v1.0.1-lite) 下载并解压 `hongguo-module-1.0.1-source.zip`。使用 JDK 17 和 Android SDK Platform 36，在解压后的项目根目录运行 `bash gradlew :app:assembleDebug`。

基线为上游提交 [ae5d678](https://github.com/KEJIYUNB/hongguo/commit/ae5d6781fcba23e3954654cd143f5142b8752fbf)。源码按 [GPL-3.0](LICENSE) 发布。
