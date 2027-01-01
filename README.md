# MirrorPhone

[English](README.en.md) | 简体中文

在 Intel Mac（包括黑苹果）上通过无线或有线方式镜像并控制 iPhone 的 macOS 应用。

> **非官方声明**：MirrorPhone 不是 Apple 官方产品，与 Apple Inc. 无关。iPhone 是 Apple Inc. 的商标。本项目为社区开源软件，按 MIT 许可证提供，不提供任何担保。

> **来源声明**：本项目 fork 自 [az-13/mirrorcord](https://github.com/az-13/mirrorcord)（MIT 许可证，Copyright © 2026 az-13）。上游的版权声明与许可证全文见 [LICENSE](LICENSE)。本仓库在上游基础上做了裁剪、修复、文档整理与重新打包，详见下方「与上游的区别」。

![MirrorPhone 图标](packaging/MirrorPhone-1024.png)

## v1.1.0 更新摘要

- 新增**实验性**的镜像画面拖框 OCR：按住 Option 用鼠标框选画面文字，在本机识别后复制到 Mac 剪贴板。真实鼠标手势目前仍待实机验收，详见下文。
- 核对并同步 iOS 27.4 下的无线触控、全屏横屏跟随与返回竖屏；公开版继续保持独立名称、图标和 Bundle ID。
- **无线声音已移除**：只有有线 USB 采集路径播放 iPhone 声音。无线音频旁路会造成手机和 Mac 双响，实验路径未收入本版本。

## 它能做什么

MirrorPhone 把 iPhone 画面实时显示在 Mac 窗口里，让你用鼠标、触控板和键盘直接操作手机，不需要 T2 芯片或 Apple Silicon。

### 功能一览

- **无线镜像**：iPhone 与 Mac 在同一局域网即可使用，1216×2656 H.264 硬件解码。Intel 黑苹果实测画面约 37–59 fps（随内容与网络变化），抽样窗口解码中位约 14–25 ms、0 丢帧。
- **有线镜像**：USB 连接，画面走系统摄像头采集通道，延迟通常低于无线。
- **触控与手势**：单击点按、按住拖动滑动、右键长按、双指滚动、捏合缩放、旋转、双指轻点两下智能缩放，以及 Home、App Switcher、Spotlight、Control Center。
- **无线触控与横屏跟随**：iOS 27.4 实测可在 Wi‑Fi 镜像内点开应用、点击全屏播放；手机进入 rot270 时窗口横向显示，返回主屏后恢复竖屏。
- **键盘输入**：Mac 键盘向手机输入文字；非 ASCII 字符和“粘贴到 iPhone”通过 iPhone 自己的剪贴板与手机端粘贴完成。
- **实验性画面 OCR**：在镜像画面中按住 Option 并用左键拖框，松开后由本机 Apple Vision 识别选区文字并写入 Mac 剪贴板，可在 Mac 应用里按 ⌘V。详见「实验性拖框 OCR」。
- **声音**：只有有线模式可把 iPhone 声音同步到 Mac 播放，并可单独静音 Mac 端；无线模式没有声音输出。
- **状态与窗口**：真实时间与电量、窗口置顶、缩放、点击位置提示、延迟统计和截图保存。

### 实测环境与验证边界

- Mac：Intel 处理器黑苹果（i7-12700H + RTX 3060），macOS 26.7.5。
- iPhone：iPhone 17 Pro，iOS 27.4（build 24D5036l）。
- 已实机验证：装载开发者镜像后 Wi‑Fi H.264 出画、Native Control 就绪、实际点按进入应用和视频全屏、横竖屏切换、键盘与无线画面持续传输。
- **仍待实机验收**：安装包内“真实鼠标按住 Option → 拖框 → 松开 → Mac 粘贴”的完整交互。目前通过的是从最终源码抽出的 OCR 核心离线测试：中英文合成图能从全图识别三行，中间框只返回框内一行；0°/90°/180°/270° 与旋转后坐标探针通过。实机界面工具未能完成长按拖框，运行日志也没有成功复制记录。因此请不要把此功能视为成熟的原生文字选择。

## 系统要求

| 项目 | 要求 |
| --- | --- |
| Mac | macOS 13 或更高；Intel 与 Apple Silicon 均可（Release 包为 x86_64，Apple Silicon 可按下方步骤自行编译） |
| iPhone | 无线镜像需 iOS 27 或更高；USB 画面可在更低版本工作，控制能力依系统服务而定 |
| 网络 | 无线模式需 Mac 与 iPhone 在同一局域网，建议 5 GHz / 6 GHz Wi‑Fi |
| 开发者模式 | iPhone 需开启「设置 → 隐私与安全性 → 开发者模式」，开启后按提示重启 |
| 开发者镜像 | 控制依赖 Apple Developer Disk Image；首次使用、iPhone 重启或系统更新后可能需要重新装载 |

## 安装

### 下载 Release 包

1. 在本仓库 [Releases](https://github.com/bo1uo-L/mirrorphone-macos/releases) 下载新版 `MirrorPhone-macOS-x86_64.zip` 与同名 `.sha256` 校验文件。
2. 解压得到 `MirrorPhone.app`，移到「应用程序」。它使用独立 Bundle ID `com.mirrorphone.app`、名称和图标，不会替换自用或其他镜像应用。
3. 本应用是 ad-hoc 签名并启用 Hardened Runtime，未经 Apple 公证。首次打开若被拦截，请右键 → 打开，或在「系统设置 → 隐私与安全性」中点「仍要打开」。只对自己信任来源的包这样做。

### 从源码构建

需要 Xcode，实测 Xcode 26.6 可用：

```sh
git clone https://github.com/bo1uo-L/mirrorphone-macos.git
cd mirrorphone-macos
xcodebuild -project MirrorPhone.xcodeproj -scheme MirrorPhone \
  -configuration Release -derivedDataPath ./DerivedData \
  ARCHS=x86_64 ONLY_ACTIVE_ARCH=NO \
  CODE_SIGN_IDENTITY=- CODE_SIGN_STYLE=Manual DEVELOPMENT_TEAM= \
  CODE_SIGN_INJECT_BASE_ENTITLEMENTS=NO build
```

产物在 `DerivedData/Build/Products/Release/MirrorPhone.app`。Apple Silicon 用户可去掉 `ARCHS=x86_64 ONLY_ACTIVE_ARCH=NO` 自行编译本机架构。公开源码不附带 DerivedData、构建日志或签名证书。

## 首次使用：USB、开发者模式与开发者镜像

每台 iPhone 首次使用控制功能时，先用数据线完成准备：

1. **插线信任**：数据线连接 Mac，解锁 iPhone，点「信任此电脑」并输入锁屏密码。
2. **开启开发者模式**：在 iPhone「设置 → 隐私与安全性 → 开发者模式」打开，重启后解锁并确认。
3. **装载开发者镜像**：保持 iPhone 解锁并通过 USB 连接 Mac。应用会尝试自动下载并装载 Apple 的 Developer Disk Image；也可以手动用 [pymobiledevice3](https://github.com/doronz88/pymobiledevice3)：

   ```sh
   python3 -m pip install pymobiledevice3
   pymobiledevice3 mounter auto-mount --userspace --image cryptex
   ```

   本版在 macOS 上验证时使用隔离环境中的 pymobiledevice3 11.84.0，命令返回成功，系统报告 DeveloperDiskImage mounted successfully。工具会复用已缓存的 Apple DDI；若 Apple 更新了所需构建，请使用新版工具。
4. 看到装载成功提示后打开 MirrorPhone 选 **Wi‑Fi**；此时应用可通过已经挂载的开发者服务出画并接受触控。准备阶段需要 USB，无线连接本身之后使用局域网。

### iOS 27.4 更新后为什么还要插线

iPhone 系统更新或重启后，之前挂载的开发者镜像可能不再可用，表现是 Wi‑Fi 画面可能仍出现，但控制没有就绪，或连接/装载一直重试。

本机从 iOS 27.3 更新到 iOS 27.4 后，应用自带的进程内 cryptex 上传路径卡在文件发送阶段，随后报 `mount attempt stalled` / `the iPhone stopped responding`。这发生在旧上传通道，**不代表 iOS 27.4 拒绝了该 DDI**：插 USB 后由 pymobiledevice3 走自动 cryptex 路径重新装载现有缓存（Apple 通用 DDI build 27C47，cryptex 27.3.47.0）成功，随后 Wi‑Fi H.264、触控和横屏都恢复。操作要点：

- 先解锁 iPhone，用数据线接到 Mac，确认 USB 已枚举；仅无线通常无法完成这一步补救。
- 执行上面的 `pymobiledevice3 mounter auto-mount --userspace --image cryptex`。若还不行，升级 pymobiledevice3 后重试，并保持手机解锁亮屏。
- 装好后在 MirrorPhone 中选 Wi‑Fi。实测正在等待的既有 Wi‑Fi 连接在 DDI 就绪后自动恢复；若没有，重启应用或重新选 Wi‑Fi。物理拔线后的长期持久性取决于 iOS 该次启动，重启手机后可能需要再次插线。

自动装载卡住是这个版本已知的限制；应用尚不能在所有 iOS 27.4 环境自行完成上述恢复。

## 日常使用

1. 确保 iPhone 已解锁、亮屏，并与 Mac 在同一 Wi‑Fi；无线显示不工作于锁屏状态。
2. 打开 MirrorPhone，选择 **Wi‑Fi** 或 **Cable**。
3. 指针进入镜像窗口或在画面内移动时，底部控制栏会出现；停止操作约 2 秒后自动隐藏。需要常驻可在菜单中启用 Always Show Toolbar。
4. 普通鼠标操作：单击点按，按住拖动，右键长按；双指滚动、捏合、旋转，双指轻点两下智能缩放。手机横屏时窗口跟随并保持正确方向。
5. Mac 键盘可直接输入；`⌘V` 或 Edit → Paste to iPhone 把 Mac 剪贴板文字通过手机剪贴板粘到当前输入框。

### 让无线画面更流畅

- 关闭 iPhone 低电量模式；它可能明显压低帧率。
- Mac 尽量用有线网络，手机靠近 5 GHz / 6 GHz 路由器。
- 不要无故放大窗口；镜像分辨率越高，解码、合成和旋转开销越大。
- 无线只传视频，不建立音频流。不要用有线音频的独占听感来要求无线旁路采集。

### 实验性拖框 OCR

这是从**镜像画面**取字的 Mac 本地功能，不是 iPhone 原生文字选择：

1. 在有文字的手机画面，按住 **Option（⌥）**，用鼠标左键拖出蓝色虚线矩形。普通左键拖动仍是手机滑动手势，不会进入框选。
2. 松开后，应用取当前有线或无线帧，按显示旋转方向在 Mac 后台用 Apple Vision 识别简体中文、繁体中文和英文。它按字符位置取框内文本，按从上到下、同列从左到右输出纯文本。
3. 识别成功会把结果写入 **Mac 通用剪贴板**，可在 Mac 文本应用里按 `⌘V`。过小选区、无当前画面或无识别结果会有提示；纯文本没有原网页/App 的富文本格式。

边界：它不会调用 iPhone 原生选择菜单，不读取 iPhone 剪贴板，不通过 Handoff/接力搬运内容，也不向互联网上传截图。识别可能有漏字、错字、标点误差或行顺序问题，尤其是小字、图片中文字、手写、竖排、动态画面与受保护内容。此版本的识别核心经过合成图离线测试，**真实镜像窗口中的鼠标拖框尚待实机人工验收，属于实验功能**。

## 无线声音：为什么没有

本版无线路径只有 H.264 视频和原生触控/方向控制，**没有无线音频 offer、RTP 接收、AAC-ELD 解码或 AudioQueue 输出**。没有把旧无线音量设为 0；那部分代码已从公开版移除。静音开关只影响有线 AVCapture 音频。

实验阶段的结论如下：

- **旁路采集，不是独占路由。** CoreDevice displayservice 的音频是采集手机系统输出再送到 Mac 的 tap，不是把 iPhone 的播放设备切到 Mac。实测启用后手机继续用扬声器播放，同一声音又在 Mac 输出，形成双响；正规请求里没有已证实的仅 Mac 输出或远端手机静音字段。
- **灵动岛提示随音频流出现。** 启用无线音频的实验版在实机出现了额外的灵动岛镜像捕获提示；用户预期是只有 Mac 出声且没有多余提示。移除无线音频路径、只保留视频后，本次回归不再出现该音频触发的额外提示。应用不会用遮挡像素或系统 hack 隐藏隐私指示。
- **改变手机音量的旁路被否定。** 曾试验发送标准 HID Mute；它改变手机媒体音量与 HUD，听感和操作方式都与有线差异过大，已撤回，未进入本版。系统 AirPlay 接收也不是可靠替代：本机实测只建立控制面时并未获得实际声音，因此未集成。
- **有线保留。** USB CoreMediaIO 的 muxed 设备提供同一套采集会话，`AVCaptureAudioPreviewOutput` 可有线播放且效果更接近官方；拔线后没有这条音频路径。这是本版有意选择的能力边界。

因此，本版不宣称“无线只有 Mac 出声”“无线可自动静音手机”或“无线可与官方镜像同等路由”；无线没有声音是可预期的当前行为。

## 与官方镜像的差距

MirrorPhone 使用公开可得的系统框架和逆向社区协议，不是 Apple 官方 Continuity/iPhone Mirroring，不能实现依赖 T2、私有会话、DRM 或 Continuity 通道的全部能力：

| 能力 | MirrorPhone v1.1.0 的实际情况 |
| --- | --- |
| 无线画面与基础控制 | 可用；依赖已挂载 Developer Disk Image，网络与 iOS 更新会影响准备过程 |
| 无线横屏 | 可用，经控制通道轮询方向；实际进入横屏播放已验证 |
| 无线声音、仅 Mac 出声、手机自动静音 | **不提供**；旁路 tap 会双响，没有可靠独占路由，旧实验代码已删 |
| 灵动岛额外镜像提示 | 无线视频流可能触发系统镜像指示，不能保证与官方一样无提示；本版不再叠加音频流触发项 |
| 锁屏使用 | 不支持，手机须解锁亮屏 |
| 通知、通用剪贴板、原生 Handoff | 不提供；Mac→iPhone 文本粘贴通过手机剪贴板服务，不是系统 Continuity；iPhone→Mac 没有自动剪贴板同步 |
| 原生鼠标自由选取手机文字 | 不提供；只有待验收的本机 OCR 拖框近似方案，不能拖选整段富文本或直接操作 iOS 选区手柄 |
| 拖放照片/文件 | 不支持；iOS 系统文件选择器等仍按手机端操作 |
| 相机预览 | 无线时被 iOS 隐私服务屏蔽为黑屏，可切有线 |
| 实时活动、通知中心、官方音画同步 | 不提供 |

## 已知限制

- **不能锁屏使用**：手机必须解锁亮屏，否则不能作为官方镜像的替代品。
- **拖框 OCR 仍属实验功能**：完整鼠标手势未在真实界面验收；只建议对普通屏幕文字做简单复制，并核对结果。
- **无线没有声音**：原因与限制见上节；请使用有线音频或让手机本身播放。
- **安全界面可能拒绝输入**：密码、支付、部分银行 App 的安全字段可能不接受远程触控/键盘，这是预期隐私行为。
- **开发者镜像自动装载可能卡住**：iOS 27.4 更新后本机曾卡在自带 cryptex 上传；插线用 pymobiledevice3 重新装载可恢复。该工具是独立第三方项目，不属于 MirrorPhone 包。
- **未公证**：Release 是 ad-hoc/x86_64，首次打开需右键打开；介意请自行编译。
- **有线需要摄像头和音频输入权限**：USB 画面被 macOS 当摄像头，音频预览属于音频输入权限。本应用不录制、不上传。
- **黑苹果权限提示可能被全局 AMFI 参数抑制**：若摄像头授权窗不出现，请先核对 OpenCore boot-args 是否含 `amfi_get_out_of_my_way=0x1`、`amfi=0x80`、`ipc_control_port_options=0` 等全局放宽参数。完整备份后再自行决定，本项目不修改 EFI、kext、NVRAM 或系统安全设置。

## 与上游的区别

本公开 fork 基于 Mirrorcord 2.0.2 的相应代码，主要改动：

- **新增实验性本地 OCR**：仅在 Mac 端处理用户框选的镜像帧，Apple Vision 结果写 Mac 剪贴板；普通触控手势保持原样。
- **不带无线声音**：移除无线音频实验路径，只保留有线 USB 音频采集与静音控制。
- **同步无线回归修复**：保持 Wi‑Fi H.264、Native Control、方向轮询、正确横屏变换及状态栏；iOS 27.4 更新后重装 DDI 已实机恢复。
- **删除 AirDropRadio**：避免向 `/etc/sudoers.d/` 写免密规则或开关 `awdl0`。
- **删除 Python 引擎与运行时下载**：单内置 Native 控制引擎，应用内不启动语言运行时子进程。README 中建议用户手动使用 pymobiledevice3 修复 DDI 是独立工具，不是应用内置依赖。
- **删除自动更新检查**：不在应用内查询 GitHub Release。
- **公开版独立身份**：名称、图标、Bundle ID `com.mirrorphone.app`、日志域和偏好域与上游及自用构建分开。MIT 署名与上游 LICENSE 原样保留。

底层 usbmuxd → lockdown TLS → RemoteXPC → Indigo HID/CoreDevice 协议研究归功于上游 az-13 与 pymobiledevice3 社区。

## 隐私说明

- 无遥测、广告、第三方分析 SDK、Sparkle 或自动更新检查。
- 联网用于 Apple 开发者镜像下载与 TSS 个性化签名（缺少 DDI 时），以及对局域网 iPhone 的 Bonjour/配对/传输；不上传镜像画面、音频或日志。
- 拖框 OCR 仅在用户主动拖动后在本机 Vision 运行，识别文字只写 Mac 剪贴板；日志只记字符数量，不记识别内容，也不另存用户截图。
- Mac→iPhone 粘贴通过手机剪贴板服务；没有 iPhone→Mac 自动剪贴板同步。日志不记录实际剪贴板文本。
- 诊断日志在 `~/Library/Logs/MirrorPhone.log` 和统一日志子系统 `com.mirrorphone.app`，可能含设备型号、系统版本等；公开前请自行检查并脱敏。设备标识不在本仓库中硬编码。
- 源码 Release 副本发布前会扫描用户名、本机路径、UDID、序列号、ECID、邮箱和令牌等；构建目录、个人日志和备份不进入仓库或 ZIP。

## 常见问题

**更新到 iOS 27.4 后无线一直加载、无法点击或横屏消失？**
先插 USB 解锁并执行 `pymobiledevice3 mounter auto-mount --userspace --image cryptex`，成功后回 Wi‑Fi。内部 cryptex 上传卡住与手机压根不支持无线是两回事；本机实测是前者，重装 DDI 后触控与横屏恢复。

**为什么无线播放完全没声音？**
本版有意不给无线配置音频输出。旁路采集会让手机与 Mac 双响并伴随额外提示，无法做到官方式独占；请用有线或直接让手机播放。

**能在 Mac 上直接拖选 iPhone 文字吗？**
可以试用 Option+左键拖框 OCR，但它是 Mac 本机图像识别，不是 iPhone 原生选区，也不是 Handoff；完整实机手势仍待验收。普通拖动仍控制手机。

**画面卡、翻页不丝滑？**
检查低电量模式、Wi‑Fi 频段、距离与窗口尺寸；高刷/高分辨率内容会增加解码与旋转成本。竞技游戏请用有线。

**有线模式不弹摄像头权限？**
先在系统设置核对 MirrorPhone 的摄像头权限；黑苹果再看上文 AMFI 限制说明。不要在不清楚 boot-args 的情况下照搬他人 EFI。

**提示「已损坏」或「无法验证开发者」？**
ad-hoc 未公证构建的正常 Gatekeeper 表现。右键 → 打开，或只对可信下载执行 `xattr -dr com.apple.quarantine /Applications/MirrorPhone.app`。

**能用在 Apple Silicon 上吗？**
源码可自行编译本机架构；官方附件是 x86_64，可经 Rosetta 运行但不承诺性能相同。

## 许可证与致谢

MIT。原项目 Copyright © 2026 az-13；本 fork 的修改与文档同样按 MIT 发布，全文见 [LICENSE](LICENSE)。

- [az-13/mirrorcord](https://github.com/az-13/mirrorcord)：上游应用与协议实现。
- [doronz88/pymobiledevice3](https://github.com/doronz88/pymobiledevice3)：开发者镜像装载与社区工具；仅作为手动修复 DDI 的外部工具提及。
