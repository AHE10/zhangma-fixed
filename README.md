# 掌码登录修复版

本仓库用于构建掌码 Android 登录修复测试版。源码包保存在 `source_parts/`，GitHub Actions 会将其解码、解压并构建 Android APK。

## 构建

进入 Actions 页面，运行 **Android APK** 工作流。完成后从本次运行的 Artifacts 下载 `zhangma-fixed-apk`，解压得到 `zhangma-fixed.apk`。

## 注意

APK 使用独立包名 `com.zhangma.codex.fixed`，可与原版并存，但不会继承原版登录信息或数据。未配置正式签名 Secrets 时，使用一次性测试签名，后续版本不能覆盖安装此测试包。

源码归档为 base64 分片：`source_parts/part_*`。在 Linux 环境可使用 `cat source_parts/part_* | base64 -d > source.zip` 恢复原 ZIP。