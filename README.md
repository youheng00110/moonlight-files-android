# Moonlight Files

Moonlight Files 是基于 Moonlight Android v12.2 的修改版。在平板上长按电脑卡片，点 **文件**，即可打开 Material Files 浏览电脑共享的目录，把文件下载到平板。远程桌面仍由 Moonlight 和 Sunshine 提供。

## 怎么用

1. 在平板安装 **Moonlight Files** 和 [Material Files](https://github.com/zhanghai/MaterialFiles/releases/latest)。非 Root 调试版使用包名 `com.limelight.files`，可与官方版一起安装。需要串流时，在新版里重新添加电脑并完成配对。
2. 根据两台设备的网络位置，在 Material Files 中添加下面的一种共享。
3. 回到 Moonlight Files，长按电脑卡片，选择 **文件**。在 Material Files 打开已添加的共享，选中文件并复制到平板本地的 **下载** 目录。

「文件」入口负责打开 Material Files。首次添加共享和每次复制文件都在 Material Files 中完成。电脑端可给共享设置只读权限，平板仍然可以下载文件。

## 配置文件共享

### 电脑和平板在同一局域网

在 Windows 选一个目录，右键选择 **显示更多选项 → 授予访问权限 → 特定人员**，给用于连接的 Windows 账号读取权限。在 Material Files 中选择 **添加存储 → SMB 服务器**，填写电脑的局域网 IP、共享名和 Windows 凭据。同一局域网内，电脑和平板需要能互访，电脑防火墙需要允许指定设备访问 SMB。 [Windows 文件共享说明](https://support.microsoft.com/en-us/windows/experience/connectivity-networking/file-sharing-over-a-network-in-windows)

### 电脑和平板在不同网络

如果两台设备已加入可用的 Tailscale 网络，可用 Taildrive。按官方说明启用 Windows 端共享、Android 端访问和指定目录的只读授权。然后在 Material Files 中添加 **WebDAV 服务器**，协议选 `HTTP`，主机填 `100.100.100.100`，端口填 `8080`，身份验证选 **无**。连接后，从列表中打开对应的电脑和共享目录。 [Windows 共享配置](https://tailscale.com/docs/features/taildrive?tab=windows) · [Android 访问步骤](https://tailscale.com/docs/features/taildrive?tab=android)

## 从源码构建

需要 JDK 17、Android SDK Platform 37.0、Build-Tools 36.0.0 和 NDK `29.0.14206865`。仓库的 Gradle Wrapper 使用 Gradle `9.7.1`。

在仓库根目录初始化原生库子模块，配置 `ANDROID_HOME` 指向本机 Android SDK，再运行以下命令。

```powershell
git submodule update --init --recursive
.\gradlew.bat :app:assembleNonRootDebug
```

APK 会生成在 `app/build/outputs/apk/nonRoot/debug/`。

## 上游与许可证

本项目是 [Moonlight Android v12.2](https://github.com/moonlight-stream/moonlight-android/releases/tag/v12.2) 的非官方修改版。原项目说明及作者名单见 [上游 README](README.upstream.md)，源代码按 [GPL-3.0](LICENSE.txt) 提供。
