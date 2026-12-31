# MirrorPhone for macOS

![MirrorPhone app icon](packaging/MirrorPhone-1024.png)

MirrorPhone is a native macOS window for viewing and controlling an iPhone. It works over a USB cable without needing Apple silicon or a T2 Mac, and can also mirror and control a supported iPhone over the local Wi-Fi network. The app is built with AppKit, AVFoundation, and Apple's device protocols; it does not install a language runtime or a background helper service.

MirrorPhone is an independently maintained, renamed and trimmed public fork of [Mirrorcord](https://github.com/az-13/mirrorcord) by [az-13](https://github.com/az-13). It is not the official Mirrorcord project and is not affiliated with or endorsed by its author.

## Features

- Live iPhone screen in a resizable macOS window, with hardware H.264 decoding and low-latency direct display.
- Click to tap, drag to swipe, scroll, pinch to zoom, long-press, and use the iPhone Home, App Switcher, Spotlight and Control Center actions.
- Keyboard input, including dead keys, Caps Lock, Emoji & Symbols, and Paste to iPhone (Command-V) for arbitrary text.
- iPhone audio through the Mac and a mute toggle.
- Cable and Wi-Fi connections, with Wi-Fi automatically selected again on later launches after setup.
- Portrait and landscape orientation tracking, including Wi-Fi frames whose dimensions do not change when the phone rotates.
- Real time and battery status in the mirrored window, window zoom controls, Keep on Top, click visualization, a latency meter, and screenshot export to the Desktop.
- iPad display and control support where the upstream connection and control services are available.
- A single built-in Native control engine. No Python engine, helper binary, or engine chooser is included.

## Changes in this public fork

MirrorPhone keeps the upstream MIT license and the original copyright notice. The public source differs from Mirrorcord v2.0.2 as follows:

- Renamed the app, Xcode target, menus, log domain, preferences domain, documentation and icon to MirrorPhone; the bundle identifier is `com.mirrorphone.app`.
- Replaced the icon with the new teal-to-blue dual-phone design in `packaging/` and the `AppIcon` asset catalog.
- Removed AirDropRadio and every code path that paused `awdl0`, requested administrator access or wrote a privileged rule.
- Removed the Python engine, its helper, installer, assets and engine-selection interface. Only the in-process Native engine remains.
- Removed the automatic update checker and its network request. MirrorPhone does not check for application updates.
- Kept the Wi-Fi landscape polling fix and corrected rotation-picture direction used by the final self-built fork.
- Did not add three-finger trackpad gestures; the mouse, one-finger and two-finger controls remain as in the trimmed fork.
- Added public project documentation and a clean release layout. Internal build logs, archives, backups and private machine files are not part of the source tree.

## Requirements

- macOS 13 Ventura or later. The published binary in this release is Intel `x86_64`; macOS can run it on Apple silicon through Rosetta.
- An iPhone or iPad that can pair with macOS over USB. Viewing the cable screen uses the same system capture feed as QuickTime Player.
- iPhone control requires iOS/iPadOS 17.4 or later and Developer Mode enabled on the device.
- Wi-Fi mirroring requires iOS/iPadOS 27 or later, Developer Mode, and one initial trusted USB connection.
- Building from source requires Xcode with the macOS SDK. The release was built with Xcode 26.6 and Swift 5 mode.

## Install the release

1. Download `MirrorPhone-macOS-x86_64.zip` from the GitHub Releases page and extract it.
2. Move `MirrorPhone.app` to your Applications folder. MirrorPhone has its own bundle identifier and does not replace or rename other mirroring apps.
3. The published build is ad-hoc signed and hardened at runtime, but it is not Developer ID signed or notarized. On first launch macOS may block it. Open System Settings, go to Privacy & Security, scroll to the security section, click Open Anyway, and confirm. This approval is only needed once for that downloaded copy.

## First connection over USB

1. Connect the iPhone with a data-capable USB cable, unlock it, tap Trust, and enter the iPhone passcode when asked.
2. Open MirrorPhone and choose Cable.
3. macOS may ask for Camera access when the cable video feed starts. It treats the captured iPhone display as a camera. Microphone access is used for the iPhone audio path. MirrorPhone does not record or upload either stream.
4. For control, open Settings > Privacy & Security on the iPhone and enable Developer Mode. The phone restarts; unlock it and confirm Turn On.
5. Keep the phone unlocked and connected. On first control use, or after an iOS update, MirrorPhone downloads and installs Apple's Developer Disk Image services. This can take a moment and requires internet access.

## Wi-Fi setup and use

1. Pair and trust the iPhone by cable first, then leave the cable connected.
2. In MirrorPhone choose Connect Over Wi-Fi when offered, and confirm when the app asks to turn on Wi-Fi sharing on the phone.
3. Wait until the iPhone has enabled the setting, then disconnect the cable. MirrorPhone uses Bonjour on the local network, an encrypted pairing session, and H.264 video.
4. On macOS 15 or later, allow MirrorPhone to find devices on the local network when prompted. Wi-Fi mirroring does not need Camera access.

Wi-Fi control uses the Native engine only. Older iOS releases can still be viewed over a cable, but they cannot provide the Wi-Fi screen stream used by MirrorPhone.

## Using MirrorPhone

- Move the pointer over the phone picture to show the control bar. Click to tap, drag to swipe, and use a two-finger trackpad scroll to scroll the phone.
- Pinch with two fingers on the trackpad to zoom the phone content around the pointer. Right-click or press and hold for a long press.
- Use the Mac keyboard to type into the focused iPhone text field. Command-V pastes arbitrary Unicode text through MirrorPhone's paste bridge.
- The View menu contains Home Screen, App Switcher, Spotlight, Control Center and zoom actions. The Device menu contains control, volume, lock, sound, reconnect and cable/Wi-Fi switching actions.
- The Window menu contains Keep on Top, real time and battery, click visualization and local status-bar options. File > Save Screenshot to Desktop saves a PNG of the current mirrored frame.
- Passcode, payment and other secure fields may intentionally ignore remote input. Some iPhone camera or keyboard sessions can pause while remote typing is active; MirrorPhone releases them when typing ends.

## Privacy and network use

- MirrorPhone contains no analytics, telemetry, advertising SDK, Sparkle updater or automatic update check.
- The mirrored video and audio remain on the Mac and are not recorded or uploaded. Screenshots are only written when you choose Save Screenshot to Desktop.
- USB and Wi-Fi pairing and control run locally between the Mac and the device. Wi-Fi discovery uses the local network.
- When Apple's Developer Disk Image services are missing, MirrorPhone fetches the public image files from the `doronz88/DeveloperDiskImage` GitHub mirror and requests a personalized signature from Apple's TSS server. Device chip identifiers needed for that signature go to Apple as part of this process. The image is cached locally for later connections.
- Diagnostic logs are local. The unified-log subsystem is `com.mirrorphone.app`; the plain log is `~/Library/Logs/MirrorPhone.log`. Review and redact device names or identifiers before posting a log publicly.
- The app has no sandbox and requests only Camera and Audio Input entitlements. It has no administrator helper and does not modify Wi-Fi interfaces or system security settings.

## Build from source

Open `MirrorPhone.xcodeproj` in Xcode, or use the command-line build:

```sh
xcodebuild -project MirrorPhone.xcodeproj -scheme MirrorPhone -configuration Release \
  -derivedDataPath ./DerivedData ARCHS=x86_64 ONLY_ACTIVE_ARCH=NO \
  CODE_SIGN_IDENTITY=- CODE_SIGN_STYLE=Manual DEVELOPMENT_TEAM= \
  CODE_SIGN_INJECT_BASE_ENTITLEMENTS=NO build
```

The product is written to `DerivedData/Build/Products/Release/MirrorPhone.app`. The project targets macOS 13, uses Swift 5 language mode, signs ad-hoc, enables Hardened Runtime, and includes only the Camera and Audio Input entitlements. The release build does not contain `get-task-allow`.

To package an app built from your own trusted checkout:

```sh
ditto -c -k --sequesterRsrc --keepParent MirrorPhone.app MirrorPhone-macOS-x86_64.zip
codesign --verify --deep --strict --verbose=4 MirrorPhone.app
codesign -d --entitlements :- MirrorPhone.app
lipo -archs MirrorPhone.app/Contents/MacOS/MirrorPhone
```

`scripts/build.sh` and `scripts/make-dmg.sh` are optional local packaging helpers. Review them before use. The release in this repository was built directly with `xcodebuild` and ad-hoc signed.

## Repository layout

- `MirrorPhone/` contains the Swift sources, Info.plist, entitlements, welcome artwork and `Assets.xcassets`.
- `MirrorPhone.xcodeproj/` and `project.yml` describe the Xcode project and its XcodeGen equivalent.
- `packaging/` contains the 1024 px icon master, generated iconset and `MirrorPhone.icns`.
- `scripts/` contains optional upstream-derived build and installer-image helpers, updated for MirrorPhone.
- `LICENSE` is the upstream MIT license, preserved verbatim.

## Status and limits

The public artifact is a Release, thin `x86_64` build with ad-hoc signing. The build and its archive are checked for structure, architecture and code-signature validity. Real-device behavior still depends on the iPhone/iPad model, iOS version, cable, Wi-Fi environment, Developer Mode and Apple's current Developer Disk Image services. Secure input fields are expected to opt out of remote control.

## Credits and license

MirrorPhone is derived from Mirrorcord by az-13. The original source and concepts are available at [github.com/az-13/mirrorcord](https://github.com/az-13/mirrorcord). Upstream acknowledges other open-source projects and device-protocol research in its own README; this fork is grateful for that work.

The original `LICENSE` is preserved unchanged: MIT, Copyright (c) 2026 az-13. Modified MirrorPhone branding, documentation and source changes are distributed under the same MIT terms. MirrorPhone is an independent fork and is not represented as the official upstream application.
