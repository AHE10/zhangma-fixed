# 掌码登录修复版

[![Android APK](https://github.com/AHE10/zhangma-fixed/actions/workflows/android-apk.yml/badge.svg)](https://github.com/AHE10/zhangma-fixed/actions/workflows/android-apk.yml)

## APK 下载

**[下载最新成功构建的 APK](https://github.com/AHE10/zhangma-fixed/releases/latest/download/zhangma-fixed.apk)**

只有 GitHub Actions 构建、签名和验证全部成功后，下载链接才会生效。若 Releases 页面暂时为空，说明还没有成功发布的 APK。

## 修复内容

- 修复设备码登录异步通知竞争：旧登录请求迟到的失败通知不会清除新登录请求。
- 登录请求启动期间阻止重复发起。
- 使用独立 Android 包名 `com.zhangma.codex.fixed`，可与原版并存。

## 安装说明

修复版是新的应用实例，不会自动继承原版的登录凭据、设置或工作区；首次启动需要重新登录。

当前自动构建使用一次性测试签名，适合首次安装测试。由于没有原版签名密钥，不能保证覆盖安装原版；每次构建的临时签名也不适用于后续覆盖更新。若要持续升级安装，需要在 GitHub Actions Secrets 配置同一份私有签名密钥。

## 构建与验证

GitHub Actions 会校验并解包 `source.tar.xz.b64`，运行登录回归测试，使用 Android SDK 35 / Build Tools 35.0.0 编译 APK，并在签名验证通过后发布到 GitHub Releases。Actions 也会保留 30 天的独立构建产物。
