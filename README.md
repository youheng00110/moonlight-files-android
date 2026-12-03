# Moonlight Files

Moonlight Files 把 Moonlight Android v12.2 和 Material Files v1.7.5 集成到同一个 Android 应用。点进已配对的电脑，应用网格里的 **文件** 图标与 **Desktop**、**Steam** 等串流入口并排。点 **文件** 就能在应用内浏览共享目录、把文件复制到平板。

## 怎么用

1. 在平板安装 **Moonlight Files**。从 v12.2 的文件入口版升级时，可以用同一签名的 APK 覆盖安装，保留原来的配对记录。首次安装时先添加电脑并配对。
2. 点进电脑，在应用列表点 **文件**，根据两台设备的网络位置添加下面的一种共享。
3. 打开已添加的共享，选中文件并复制到平板本地的 **下载** 目录。如果系统询问文件访问权限，可以在平板上授权后再复制。

文件管理器已随 APK 打包。首次需要添加 Windows 共享。电脑端可给共享设置只读权限，平板仍可以下载文件。

## 配置文件共享

### 电脑和平板在同一局域网

在 Windows 选一个目录，右键选择 **显示更多选项 → 授予访问权限 → 特定人员**，给用于连接的 Windows 账号读取权限。在 Material Files 中选择 **添加存储 → SMB 服务器**，填写电脑的局域网 IP、共享名和 Windows 凭据。同一局域网内，电脑和平板需要能互访，电脑防火墙需要允许指定设备访问 SMB。 [Windows 文件共享说明](https://support.microsoft.com/en-us/windows/experience/connectivity-networking/file-sharing-over-a-network-in-windows)

### 电脑和平板在不同网络

如果两台设备已加入可用的 Tailscale 网络，可用 Taildrive。按官方说明启用 Windows 端共享、Android 端访问和指定目录的只读授权。然后在 Material Files 中添加 **WebDAV 服务器**，协议选 `HTTP`，主机填 `100.100.100.100`，端口填 `8080`，身份验证选 **无**。连接后，从列表中打开对应的电脑和共享目录。 [Windows 共享配置](https://tailscale.com/docs/features/taildrive?tab=windows) · [Android 访问步骤](https://tailscale.com/docs/features/taildrive?tab=android)

## 从源码构建

需要 JDK 17、Android SDK Platform 37.2、Build-Tools 36.0.0 和 37.0.0、NDK `29.0.14206865`、CMake `3.22.1`。仓库的 Gradle Wrapper 使用 Gradle `9.7.1`。集成版最低支持 Android 6.0。

在仓库根目录初始化原生库子模块，配置 `ANDROID_HOME` 指向本机 Android SDK，再运行以下命令。

```powershell
git submodule update --init --recursive
.\gradlew.bat :app:assembleNonRootDebug
```

APK 会生成在 `app/build/outputs/apk/nonRoot/debug/`。

## 上游与许可证

本项目基于 [Moonlight Android v12.2](https://github.com/moonlight-stream/moonlight-android/releases/tag/v12.2)，内置由 Hai Zhang 开发的 [Material Files v1.7.5](https://github.com/zhanghai/MaterialFiles/releases/tag/v1.7.5)。Moonlight 的作者名单见 [上游 README](README.upstream.md)。两部分的许可证分别见 [Moonlight GPL-3.0](LICENSE.txt) 和 [Material Files GPL-3.0](materialfiles/LICENSE)。
