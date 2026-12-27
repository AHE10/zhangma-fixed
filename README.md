# 掌码登录修复版

本仓库包含 Android APK 云构建工作流。应用源码通过单独上传的 `source.zip` 提供。

## 首次构建

1. 下载本项目提供的 `zhangma-source-upload.zip`。
2. 在 GitHub 仓库首页点击 **Add file → Upload files**，上传该文件，并将仓库中的文件名改为 `source.zip`（注意：必须是 ZIP 文件本身，不要解压到仓库）。
3. 提交上传。
4. 打开 **Actions → Android APK → Run workflow**。
5. 构建结束后，下载名为 `zhangma-fixed-apk` 的 Artifact ZIP，解压后即可取得 `zhangma-fixed.apk`。

## 安装说明

APK 使用独立包名 `com.zhangma.codex.fixed`，因此可以与原掌码并存，不需要先卸载旧版。它不会继承旧版应用数据，首次启动需要重新登录。

当前未配置原版签名密钥，云构建使用临时测试签名。后续每次构建的签名都不同，因此新构建不能直接覆盖安装旧的测试版；如需可升级安装，需要配置稳定的私有签名密钥。
