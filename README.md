# 掌码登录修复版

[![Android APK](https://github.com/AHE10/zhangma-fixed/actions/workflows/android-apk.yml/badge.svg)](https://github.com/AHE10/zhangma-fixed/actions/workflows/android-apk.yml)

## 📥 APK 下载

**[下载最新 APK（zhangma-fixed.apk）](https://github.com/AHE10/zhangma-fixed/releases/latest/download/zhangma-fixed.apk)**

首次成功构建后，上面的链接会直接下载最新 APK，不需要进入 Actions 查找构建产物。每次成功构建都会自动更新 GitHub Releases 中的最新版本。

## 首次构建说明

仓库需要有完整的 `source.zip` 源码压缩包。将源码 ZIP 上传到仓库根目录，文件名必须为 `source.zip`，提交后 GitHub Actions 会自动构建并发布 APK。

## 安装说明

APK 使用独立包名 `com.zhangma.codex.fixed`，可与原版掌码并存，不需要先卸载旧版。修复版是新的应用实例，不会继承原版的登录凭据、设置或工作区；首次启动需要重新登录。

当前工作流使用一次性测试签名，适合首次安装测试。由于没有原版签名密钥，不能保证覆盖安装旧版；每次构建的临时签名也不适用于后续覆盖更新。若要持续升级安装，需要在 GitHub Actions Secrets 配置同一份私有签名密钥。
