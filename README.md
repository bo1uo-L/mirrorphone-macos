# MirrorPhone

[English](README.en.md) | 简体中文

在 Intel Mac（包括黑苹果）上无线/有线镜像并控制 iPhone 的 macOS 应用。

> **非官方声明**：MirrorPhone 不是 Apple 官方产品，与 Apple Inc. 无关。iPhone 是 Apple Inc. 的商标。本项目为社区开源软件，按 MIT 许可证提供，不提供任何担保。

> **来源声明**：本项目 fork 自 [az-13/mirrorcord](https://github.com/az-13/mirrorcord)（MIT 许可证，Copyright © 2026 az-13）。原项目的版权声明与许可证全文见 [LICENSE](LICENSE)。本仓库在此基础上做了裁剪、修复与重新打包，改动清单见下方「与上游的区别」。

![MirrorPhone 图标](packaging/MirrorPhone-1024.png)

## 它能做什么

MirrorPhone 把 iPhone 的画面实时投到 Mac 窗口里，并让你用鼠标、触控板和键盘直接操作手机——不需要 T2 芯片，不需要 Apple Silicon，Intel Mac 和黑苹果也能用。

### 功能一览

- **无线镜像**：iPhone 与 Mac 在同一局域网即可连接，H.264 硬件解码，实测 43–59 fps，操作延迟约 50–100 ms（取决于网络）。
- **有线镜像**：USB 连接，画面走系统摄像头通道，帧率最高 60 fps，延迟更低。
- **完整触控控制**：点击、拖动、滑动翻页、长按、双指滚动、双指捏合缩放、双指旋转、双指轻点两下智能缩放、右键长按。
- **横屏跟随**：手机横过来（视频、游戏），Mac 窗口自动旋转跟随；无线模式下同样有效。
- **键盘输入**：Mac 键盘直接打字到手机，非 ASCII 字符（如中文）经剪贴板通道送达。
- **剪贴板**：Mac 复制的文本可粘贴到 iPhone。
- **声音**：手机声音可同步到 Mac 播放（有线模式最稳定）。
- **真实电量**：窗口显示 iPhone 实时电量。
- **窗口行为**：可置顶、缩放，画面等比适配。

### 实测环境

- Mac：Intel 处理器黑苹果（华硕 ROG 幻16 2022，i7-12700H + RTX 3060 独显直连），macOS 26（Tahoe）
- iPhone：iPhone 17 Pro，iOS 27.3
- 无线：1216×2656 H.264 硬解，43–56 fps，解码约 14–15 ms/帧，0 丢帧

## 系统要求

| 项目 | 要求 |
|---|---|
| Mac | macOS 13 或更高；Intel 与 Apple Silicon 均可（Release 包为 x86_64，Apple Silicon 请自行编译） |
| iPhone | 无线模式需 iOS 27 或更高；有线模式要求较低 |
| 网络 | 无线模式需 Mac 与 iPhone 在同一局域网，建议 5 GHz / 6 GHz Wi-Fi |
| 开发者模式 | iPhone 需开启「开发者模式」（设置 → 隐私与安全性 → 开发者模式），开启后需重启手机 |

## 安装

### 方式一：下载 Release 包（推荐）

1. 在本仓库 [Releases](../../releases) 下载 `MirrorPhone-macOS-x86_64.zip`，解压得到 `MirrorPhone.app`。
2. 把 `MirrorPhone.app` 拖到「应用程序」文件夹。
3. 本应用未经 Apple 公证，首次打开请**右键点击 → 打开**，在弹窗中确认；或在「系统设置 → 隐私与安全性」中点「仍要打开」。

### 方式二：自行编译

需要 Xcode 15.2 或更高（实测 Xcode 26.6 可用）：

```bash
git clone https://github.com/bo1uo-L/mirrorphone-macos.git
cd mirrorphone-macos
xcodebuild -project MirrorPhone.xcodeproj -scheme MirrorPhone \
  -configuration Release -arch x86_64 \
  CODE_SIGN_STYLE=Manual CODE_SIGN_IDENTITY="-" build
```

产物在 DerivedData 的 `Build/Products/Release/` 下。Apple Silicon 用户去掉 `-arch x86_64` 即可。

## 首次使用（重要）

每台 iPhone **第一次**连接都必须先插线完成三件事，之后才能无线使用：

1. **插线信任**：用数据线连接 iPhone 与 Mac，手机上点「信任此电脑」并输入锁屏密码。
2. **开开发者模式**：iPhone「设置 → 隐私与安全性 → 开发者模式」打开，按提示重启手机。
3. **装开发者镜像**：镜像控制依赖 Apple 的开发者磁盘镜像（Developer Disk Image），需装到手机上。两种方式：
   - 打开 MirrorPhone 选有线模式，应用会自动尝试下载并装载；
   - 若自动装载卡住（已知问题，见下），用 [pymobiledevice3](https://github.com/doronz88/pymobiledevice3) 手动装载，插线执行一条命令：

     ```bash
     pip install pymobiledevice3
     pymobiledevice3 mounter auto-mount --userspace --image cryptex
     ```

     装载成功后拔线，打开 MirrorPhone 选无线模式即可。

> **注意**：iPhone **重启后开发者镜像会掉**，无线连接会失败。重新插线执行上面的命令装载一次即可，这是 iOS 的规矩，无法绕过。换一台新 iPhone 同样要走一遍首次流程。

## 日常使用

1. 确保 iPhone 已解锁、亮屏（与官方镜像不同，本应用不能在锁屏状态下使用），且与 Mac 在同一 Wi-Fi。
2. 打开 MirrorPhone，选择 **Wi-Fi**（无线）或 **Cable**（有线）。
3. 画面出现后即可用鼠标/触控板操作：
   - 单击 = 点按；按住拖动 = 滑动；右键长按 = 长按
   - 双指滚动 = 翻页；双指捏合 = 缩放；双指旋转 = 旋转手势；双指轻点两下 = 智能缩放
   - Mac 键盘直接输入；`Cmd+V` 粘贴 Mac 剪贴板文本到手机
4. 手机横屏时窗口自动跟随旋转。

### 让无线更流畅

- 关闭 iPhone 的**低电量模式**（会明显压帧率）。
- Mac 尽量插网线，手机连 5 GHz / 6 GHz Wi-Fi，离路由器近一些。
- 窗口别拉太大，分辨率越高解码与合成开销越大。

## 已知限制

- **不能锁屏使用**：手机必须解锁亮屏；通知不会进 Mac 通知中心，没有文件拖放和实时活动（这些是官方 Continuity 的专有通道，无 T2/非官方设备用不了）。
- **无线模式下相机预览黑屏**：iOS 无线显示服务会屏蔽相机取景画面，这是系统隐私限制；要用相机预览请切有线模式。无线画面本身不受影响。
- **安全界面可能拒绝输入**：密码、Apple Pay、部分银行 App 的安全界面可能拒绝远程触控/键盘。
- **开发者镜像自动装载可能卡住**：应用自带的镜像上传通道在 iOS 27.3 上实测会卡死重试，推荐用上文 pymobiledevice3 命令装载（约 12 秒）。
- **未公证**：Release 包为 ad-hoc 签名，首次打开需右键打开；介意者请自行编译。
- **有线模式需要摄像头权限**：有线画面走系统摄像头通道，首次使用会请求摄像头/麦克风权限，请允许。若弹窗始终不出现，黑苹果用户请检查 OpenCore boot-args 是否含 `amfi_get_out_of_my_way=0x1`、`amfi=0x80`、`ipc_control_port_options=0` 等全局 AMFI 放松参数——实测这三项会让系统把第三方进程误标为平台二进制、直接拒绝权限弹窗；驱动若靠 NMTrust 等白名单机制加载，删掉这三项即可恢复（改 EFI 前请先完整备份）。

## 与上游的区别

本 fork 基于 Mirrorcord 2.0.2，主要改动：

- **删除 AirDropRadio**：上游该组件会往 `/etc/sudoers.d/` 写免密 sudo 规则并开关 awdl0 网卡，对黑苹果的隔空投送弊大于利，整删。
- **删除 Python 引擎**：上游可选的 pymobiledevice3 Python 后端会在运行时从 PyPI 下载约 200 MB 依赖；本 fork 只保留原生控制引擎，应用内零子进程、零运行时下载依赖。
- **删除更新检查**：不再联网查 GitHub 更新。剩余联网仅开发者镜像下载与 Apple TSS 签名（装镜像必需）。
- **修复无线横屏跟随**：无线视频流尺寸不随方向变化，改为轮询控制通道的方向信息旋转窗口（修复了轮询开关被首帧覆盖的问题）。
- **改名与新图标**：公开版更名为 MirrorPhone，使用原创图标与独立 Bundle ID，避免与官方产品混淆。
- 实测验证：Intel 黑苹果 + macOS 26 + iOS 27.3 有线/无线双通。

未改动上游的核心协议实现（usbmuxd → lockdown TLS → RemoteXPC → Indigo HID、CoreDevice 显示服务等），这部分功劳归上游作者 az-13。

## 隐私说明

- 无遥测、无数据外传、无第三方依赖。
- 联网仅两处：下载 Apple 开发者镜像（逐文件哈希校验）、向 Apple TSS 服务器请求镜像签名（Xcode 同款流程）。
- 配对记录读取系统已有的 usbmuxd 记录，私钥只在内存中使用，不落盘、不外传。
- 剪贴板内容只写入 iPhone，不进日志。
- 日志在 `~/Library/Logs/MirrorPhone.log`，含设备型号等信息，分享日志前请自行检查。

## 常见问题

**无线连不上 / 一直转圈？**
先确认：手机已解锁亮屏、同一 Wi-Fi、低电量模式关闭。若手机重启过，插线重装开发者镜像（见「首次使用」第 3 步）。

**画面卡、翻页不丝滑？**
多半是网络或低电量模式。关低电量、Mac 插网线、手机连 5 GHz、窗口调小。无线延迟 50–100 ms 属正常，竞技游戏请用有线。

**有线模式不弹摄像头权限？**
黑苹果见上文「已知限制」中 boot-args 一条；普通 Mac 检查「系统设置 → 隐私与安全性 → 摄像头」里是否允许了 MirrorPhone。

**打开提示「已损坏」或「无法验证开发者」？**
未公证应用的正常现象。右键 → 打开，或执行 `xattr -dr com.apple.quarantine /Applications/MirrorPhone.app` 后再打开（仅当你信任本仓库的 Release 包时）。

**能用在 Apple Silicon 上吗？**
源码可以，Release 包是 x86_64（Rosetta 可运行，但建议按上文自行编译 arm64）。

## 许可证

MIT。原项目 Copyright © 2026 az-13，本 fork 的改动同样以 MIT 发布。全文见 [LICENSE](LICENSE)。

## 致谢

- [az-13/mirrorcord](https://github.com/az-13/mirrorcord) —— 上游项目，本应用的全部核心能力来自它
- [doronz88/pymobiledevice3](https://github.com/doronz88/pymobiledevice3) —— 开发者镜像装载工具
