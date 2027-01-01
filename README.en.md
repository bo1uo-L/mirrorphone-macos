# MirrorPhone

English | [简体中文](README.md)

Mirror and control an iPhone from an Intel Mac, including a Hackintosh, over Wi-Fi or USB.

> **Unofficial notice:** MirrorPhone is an independent community project. It is not an Apple product and is not affiliated with or endorsed by Apple Inc. iPhone is a trademark of Apple Inc. This software is provided under the MIT License without warranty.

> **Source notice:** MirrorPhone is a fork of [az-13/mirrorcord](https://github.com/az-13/mirrorcord), Copyright © 2026 az-13, used under the MIT License. The original notice and full license are preserved in [LICENSE](LICENSE). This repository trims, fixes and repackages that work as described under “Changes in this public fork”.

![MirrorPhone app icon](packaging/MirrorPhone-1024.png)

## What is new in v1.1.0

- **Experimental OCR from a dragged box:** hold Option and drag over text in the mirrored picture, and Apple Vision recognizes it locally and places it on the Mac clipboard. The complete real-mouse interaction is still awaiting validation on a live mirrored image; see below.
- The Wi-Fi touch and landscape regression was checked on iOS 27.4, including tapping into an app, entering full-screen landscape video and returning to portrait.
- **Wireless audio is not included.** Only the wired USB capture path can play iPhone sound through the Mac. The experimental Wi-Fi bypass caused double playback and is not part of this release.

## Features

MirrorPhone shows the iPhone in a native macOS window and turns mouse, trackpad and keyboard input into control of the phone. It does not require a T2 chip or Apple silicon.

- **Wi-Fi picture:** 1216×2656 H.264 with hardware decoding. An Intel Hackintosh test showed roughly 37–59 fps depending on content and network activity; sampled decoding windows had a median around 14–25 ms and zero dropped frames.
- **USB picture:** the cable path uses macOS’s camera capture of the iPhone display and generally has lower latency than Wi-Fi.
- **Touch and gestures:** click to tap, press and drag, right-click for a long press, two-finger scrolling, pinch, rotation, two-finger smart zoom, plus Home, App Switcher, Spotlight and Control Center.
- **Wi-Fi touch and rotation:** on iPhone 17 Pro with iOS 27.4, a tap in the Wi-Fi mirror opened an app and full-screen video. The window followed rot270 into landscape and returned to portrait at rot0.
- **Keyboard and outgoing paste:** type from the Mac keyboard. Non-ASCII input and Paste to iPhone use the iPhone’s native pasteboard service and a phone-side paste.
- **Experimental picture OCR:** Option + left-drag draws a blue selection rectangle; on release, on-device Vision recognizes the selected text and copies plain text to the Mac clipboard for Command-V in Mac apps. See “Experimental dragged-box OCR”.
- **Sound:** wired USB mode can play iPhone audio through the Mac and mute the Mac side separately. Wi-Fi mode deliberately has no sound output.
- **Window tools:** real time and battery, Keep on Top, zoom, click visualization, latency statistics and screenshot export.

### Tested environment and what remains unverified

- Mac: Intel Hackintosh, Intel Core i7-12700H and NVIDIA RTX 3060 running macOS 26.7.5.
- iPhone: iPhone 17 Pro running iOS 27.4 build 24D5036l.
- Verified on hardware: after the Developer Disk Image was mounted, Wi-Fi H.264 video decoded, Native Control became ready, real taps opened an app and full-screen video, rotation followed portrait → landscape → portrait, and Wi-Fi picture/input stayed active.
- **Still awaiting live validation:** the end-to-end installed-app gesture “hold Option with the real mouse → drag a box → release → paste on the Mac”. The passing tests exercise the OCR core extracted from the final source on synthetic Chinese/English pictures: a full-frame selection recognized all three lines, while a middle-only selection returned only its own line. Rotation probes passed for 0°, 90°, 180° and 270°, including selection coordinates after rotation. The automated UI tool could not finish the Option-hold drag, and the runtime log contains no successful copy event. Treat this as an experimental OCR convenience, not mature native text selection.

## Requirements

| Item | Requirement |
| --- | --- |
| Mac | macOS 13 Ventura or later. The Release is thin x86_64; Apple silicon users can build their native architecture from source or try the published binary through Rosetta. |
| iPhone | Wi-Fi mirroring requires iOS 27 or later in testing. USB picture capture can work on older versions; control depends on the services that version exposes. |
| Network | Mac and iPhone on the same LAN, preferably a 5 GHz or 6 GHz Wi-Fi network. |
| Developer Mode | Enable Settings → Privacy & Security → Developer Mode on the iPhone and follow the restart prompt. |
| Developer Disk Image | Control requires Apple’s DDI. It may need preparation on first use, after an iPhone restart, or after an iOS update. |

## Install

### Download the Release

1. On the repository’s [Releases](https://github.com/bo1uo-L/mirrorphone-macos/releases) page, download `MirrorPhone-macOS-x86_64.zip` and the matching `.sha256` file.
2. Extract `MirrorPhone.app` and move it to Applications. It uses the independent bundle identifier `com.mirrorphone.app`, its own name, icon, preferences and log domain.
3. The build is ad-hoc signed with Hardened Runtime and is not notarized by Apple. If Gatekeeper blocks the first launch, use right-click → Open or System Settings → Privacy & Security → Open Anyway. Only approve a copy whose source you trust.

### Build from source

Xcode is required; the release was built with Xcode 26.6:

```sh
git clone https://github.com/bo1uo-L/mirrorphone-macos.git
cd mirrorphone-macos
xcodebuild -project MirrorPhone.xcodeproj -scheme MirrorPhone \
  -configuration Release -derivedDataPath ./DerivedData \
  ARCHS=x86_64 ONLY_ACTIVE_ARCH=NO \
  CODE_SIGN_IDENTITY=- CODE_SIGN_STYLE=Manual DEVELOPMENT_TEAM= \
  CODE_SIGN_INJECT_BASE_ENTITLEMENTS=NO build
```

The product is written to `DerivedData/Build/Products/Release/MirrorPhone.app`. Apple silicon users can omit `ARCHS=x86_64 ONLY_ACTIVE_ARCH=NO` to build for the host. The public source tree contains no DerivedData, private logs or signing certificate.

## First-time setup: USB, Developer Mode and Developer Disk Image

Prepare each iPhone with a data cable before expecting wireless control:

1. **Trust the Mac:** connect by USB, unlock the iPhone, tap Trust and enter its passcode.
2. **Enable Developer Mode:** open Settings → Privacy & Security → Developer Mode, restart when requested, then unlock and confirm.
3. **Install the Developer Disk Image:** keep the iPhone unlocked and connected by USB. MirrorPhone normally offers to download and mount Apple’s image automatically. You can also use [pymobiledevice3](https://github.com/doronz88/pymobiledevice3) manually:

   ```sh
   python3 -m pip install pymobiledevice3
   pymobiledevice3 mounter auto-mount --userspace --image cryptex
   ```

   The verification used pymobiledevice3 11.84.0 in an isolated environment. It exited successfully and reported `DeveloperDiskImage mounted successfully`. The tool reuses Apple’s cached DDI; use a newer tool if Apple changes the required build.
4. After a successful mount, open MirrorPhone and choose **Wi-Fi**. Preparation uses USB; the subsequent Wi-Fi stream and control run on the local network.

### Why an iOS 27.4 update can require the cable again

An iOS update or restart can invalidate the previously mounted Developer Disk Image. Wi-Fi may then remain unusable for control or the app may keep retrying the mount.

After updating the test phone from iOS 27.3 to iOS 27.4, MirrorPhone’s in-process cryptex uploader stalled during file transfer and reported `mount attempt stalled` / `the iPhone stopped responding`. The stall was in that upload path; **it did not mean that iOS 27.4 rejected the image**. With USB enumerated and the phone unlocked, pymobiledevice3 mounted the existing cached generic DDI (build 27C47, cryptex 27.3.47.0) through the automatic cryptex path. Wi-Fi H.264, touch and landscape rotation then recovered without changing the app’s wireless protocol.

- Unlock the iPhone, attach a data cable and make sure USB is enumerated. A Wi-Fi-only connection generally cannot repair the missing image.
- Run `pymobiledevice3 mounter auto-mount --userspace --image cryptex`. If necessary, update pymobiledevice3 and retry while keeping the phone unlocked and awake.
- Select Wi-Fi in MirrorPhone. In the test, an already waiting Wi-Fi connection resumed when the DDI appeared. If yours does not, relaunch the app or select Wi-Fi again. Persistence after physically unplugging depends on that boot session; another phone restart can require the cable procedure again.

The built-in upload stall is a known limitation of this release. The app cannot yet repair every iOS 27.4 setup without the external tool.

## Using MirrorPhone

1. Keep the iPhone unlocked and its screen on, on the same Wi-Fi as the Mac. This is not a lock-screen mirroring feature.
2. Open MirrorPhone and choose **Wi-Fi** or **Cable**.
3. Entering or moving the pointer inside the mirror window shows the bottom controls. About two seconds after activity stops they fade; Always Show Toolbar pins them.
4. Ordinary mouse actions control the phone: click to tap, drag to swipe and right-click to long-press. Trackpad two-finger scroll, pinch, rotate and two-finger double-tap zoom are also available. The window follows the phone into landscape with the picture upright.
5. Type with the Mac keyboard. Command-V or Edit → Paste to iPhone sends the Mac clipboard’s text through the phone’s pasteboard to the focused iPhone field.

### Wi-Fi performance tips

- Turn off Low Power Mode on the iPhone; it can reduce frame rate substantially.
- Prefer wired Ethernet on the Mac and a nearby 5 GHz/6 GHz access point for the phone.
- Avoid enlarging the window unnecessarily; more pixels increase decoding, compositing and rotation work.
- Wi-Fi carries video only and opens no audio stream. Do not expect it to provide wired-like exclusive audio playback.

### Experimental dragged-box OCR

This is local text extraction from the **rendered picture** on the Mac. It is not iPhone-native text selection.

1. With text visible in the phone picture, hold **Option (⌥)** and left-drag a blue, white-dashed rectangle. An ordinary drag without Option continues to control the iPhone.
2. On release, the app takes the current wired or wireless frame, orients it according to the displayed rotation, and runs Apple Vision on a background queue on the Mac. Recognition covers Simplified Chinese, Traditional Chinese and English. Character boxes inside the dragged area are kept, then output as plain text ordered from top to bottom and left to right.
3. A non-empty result replaces the **Mac general pasteboard** and can be pasted with Command-V in Mac text apps. A tiny selection, unavailable picture or empty recognition result shows a message. Formatting, images and links from the original app are not preserved.

Limits: the feature does not invoke the native iPhone selection menu, read the iPhone pasteboard, transfer through Handoff/Universal Clipboard, or upload the screenshot. OCR can miss or misread characters and punctuation, reorder lines, and struggle with small print, text inside images, handwriting, vertical text, motion and protected content. The recognition core has offline synthetic-image evidence only; **the real mouse drag in the installed app remains to be accepted manually on a live mirror and is experimental**.

## Wireless audio: why it is absent

The wireless path in this release contains only H.264 video and native touch/orientation control. It has **no wireless audio offer, RTP audio receiver, AAC-ELD decoder or AudioQueue output**. The old wireless output was not merely set to zero volume: it was removed from the public source. The mute menu affects wired AVCapture audio only.

Findings from the experiment:

- **A bypass tap, not exclusive routing.** CoreDevice displayservice audio captured the phone’s system output and sent a copy to the Mac. It did not switch the iPhone’s playback route. In listening tests the iPhone kept playing through its own speaker while the Mac played the same sound again, producing double playback. The documented request fields exposed no verified Mac-only route or remote phone-mute control.
- **The Dynamic Island mirroring indication accompanied the audio stream.** In the experimental build with wireless audio enabled, real-device use showed an additional mirroring capture indicator in the Dynamic Island. The desired behavior was Mac-only sound without an extra prompt. After removing the wireless audio path and shipping video only, the extra audio-triggered prompt did not appear in the acceptance regression. MirrorPhone does not paint over or hack around iOS privacy indicators. Video capture itself remains subject to iOS’s screen-sharing indicators and may differ from Apple’s official presentation.
- **Forcing phone volume was rejected.** A standard HID Mute experiment changed the phone’s media volume and showed its volume HUD; the behavior was too different from the wired path and was removed. It is not in this release. System AirPlay was not a reliable substitute: on this Mac an experimental session reached control-plane messages but did not produce audible sound, so it was not integrated.
- **Wired sound remains.** A USB CoreMediaIO muxed iPhone capture session provides video and `AVCaptureAudioPreviewOutput` audio with behavior closer to the official feature. Without the cable there is no such audio path in MirrorPhone. This omission is intentional.

Accordingly this release makes no claim that Wi-Fi alone is Mac-only, automatically silences the phone, or matches Apple’s official audio routing. No sound in Wi-Fi mode is expected behavior.

## Differences from Apple’s iPhone Mirroring

MirrorPhone uses public macOS frameworks and community-reverse-engineered device protocols. It is not Apple Continuity or official iPhone Mirroring and cannot reproduce features that rely on T2, private sessions, DRM or Continuity-only channels.

| Capability | Actual state in MirrorPhone v1.1.0 |
| --- | --- |
| Wi-Fi picture and basic control | Works when the Developer Disk Image is mounted; preparation is affected by iOS updates and the network. |
| Wi-Fi landscape | Works by polling orientation over the control channel; full-screen landscape playback was tested on hardware. |
| Wireless sound, Mac-only audio, automatic phone mute | **Not provided.** The bypass tap double-plays and no reliable exclusive route was found; the old experimental code was removed. |
| Extra Dynamic Island mirroring prompt | The video capture service can show iOS’s mirroring indicator; official-like absence is not guaranteed, and this release adds no audio-triggered indicator. |
| Locked-phone use | Not supported; the phone must be unlocked with its screen on. |
| Notifications, Universal Clipboard, native Handoff | Not provided. Mac → iPhone text paste uses the phone pasteboard service, not Continuity. There is no automatic iPhone → Mac clipboard sync. |
| Free desktop-style mouse text selection inside the phone | Not provided. An experimental OCR rectangle is the only approximation and is still awaiting live gesture acceptance; it cannot manipulate native selection handles or rich text. |
| Drag-and-drop photos/files | Not supported. File pickers and similar actions remain on the phone. |
| Camera preview in Wi-Fi mode | iOS privacy services show a black preview; use USB if preview is needed. |
| Live Activities, Mac Notification Center, official audio/video synchronization | Not provided. |

## Known limitations

- **No lock-screen operation.** The iPhone must be unlocked and awake.
- **OCR is experimental.** The full drag gesture has not been validated in the real UI. Check recognized text before relying on it.
- **No wireless sound.** Use wired audio or let the phone play aloud; details are above.
- **Secure fields may ignore remote input.** Passkeys, payments, passwords and some banking UIs may reject synthesized touch or keys.
- **Built-in Developer Disk Image mounting can stall.** After the iOS 27.4 update the in-process cryptex uploader stalled on the test machine; the external pymobiledevice3 USB route repaired it. That tool is a separate project and is not bundled with MirrorPhone.
- **Not notarized.** The Release is thin x86_64 with ad-hoc signing; right-click → Open may be required.
- **Wired mode needs Camera and Audio Input permission.** macOS exposes the USB screen as a camera and its audio preview as audio input. MirrorPhone does not record or upload either.
- **Global AMFI relaxations can suppress Hackintosh permission prompts.** If Camera authorization never appears, check whether OpenCore boot-args contain broad relaxations such as `amfi_get_out_of_my_way=0x1`, `amfi=0x80` or `ipc_control_port_options=0`. Back up everything before changing your own configuration; this project does not edit EFI, kexts, NVRAM or system security settings.

## Changes in this public fork

MirrorPhone is based on the corresponding Mirrorcord 2.0.2 code and carries these changes:

- **Experimental local OCR** processes only the picture rectangle explicitly dragged by the user and writes recognized text to the Mac clipboard. Ordinary iPhone touch gestures remain unchanged.
- **No wireless audio.** The experimental Wi-Fi audio path is absent; wired USB audio capture and mute control remain.
- **Wi-Fi regression fixes.** Wi-Fi H.264 video, the Native control engine, orientation polling, the corrected landscape transform and status bar behavior are kept together. Reinstalling the DDI restored Wi-Fi control on iOS 27.4.
- **AirDropRadio removed**, so the app does not write passwordless rules under `/etc/sudoers.d/` or toggle `awdl0`.
- **Python engine and runtime downloads removed.** One in-process Native engine remains. The pymobiledevice3 command in this README is an optional external repair tool, not an embedded dependency.
- **Automatic update checker removed.** The app does not query GitHub Releases.
- **Independent public identity.** Name, icon, bundle identifier `com.mirrorphone.app`, log subsystem and preference domain differ from upstream and private builds. The MIT credit and upstream LICENSE remain intact.

The low-level usbmuxd → lockdown TLS → RemoteXPC → Indigo HID/CoreDevice work belongs to upstream az-13 and the pymobiledevice3 community.

## Privacy and network use

- No telemetry, advertising, analytics SDK, Sparkle updater or automatic update check is included.
- Network access is used to obtain Apple’s Developer Disk Image and its TSS signature when the image is missing, and for Bonjour/pairing/device traffic on the local network. Mirror pictures, audio and logs are not uploaded.
- OCR runs with Apple Vision on the Mac only after the user drags a selection. Recognized text is written to the Mac general pasteboard; logs record only the number of characters, not their content. OCR does not save or upload a screenshot.
- Mac-to-iPhone paste uses the iPhone pasteboard service. Automatic iPhone-to-Mac clipboard synchronization is not implemented. Clipboard contents are not written to diagnostic logs.
- Diagnostic output is local at `~/Library/Logs/MirrorPhone.log` and in subsystem `com.mirrorphone.app`. It can contain device model and OS version details; review and redact it before posting publicly. No real device identifier is hard-coded in this repository.
- Before this release the public tree and packaged app were scanned for usernames, private paths, UDIDs, serial numbers, ECIDs, email addresses and tokens. Build directories, personal logs and backups are not committed or included in the app ZIP.

## FAQ

**After updating to iOS 27.4, Wi-Fi keeps loading, cannot tap, or loses landscape.**
Connect USB, unlock the phone and run `pymobiledevice3 mounter auto-mount --userspace --image cryptex`, then return to Wi-Fi. In this case the internal cryptex upload stalled; the phone was not unable to use the stream. Touch and rotation recovered after the DDI was mounted.

**Why is there no sound in Wi-Fi mode?**
This release intentionally opens no wireless audio output. The available bypass tap double-plays on the phone and Mac and showed an extra prompt; it cannot provide official-style exclusive playback. Use the cable or let the iPhone play aloud.

**Can I drag-select iPhone text directly from the Mac?**
Try Option + left-drag OCR. It is local Mac image recognition, not native iPhone selection or Handoff, and the full live gesture is still awaiting validation. Without Option, dragging still controls the phone.

**The picture is choppy.**
Check Low Power Mode, Wi-Fi band and signal, and window size. High-resolution or constantly changing content costs more to decode and rotate. Use USB for latency-sensitive games.

**No Camera permission prompt in USB mode.**
Check Camera permission for MirrorPhone in System Settings first. On a Hackintosh, review the AMFI note above; do not copy another machine’s boot-args without understanding them.

**macOS says the app is damaged or cannot verify the developer.**
That is normal Gatekeeper behavior for an unnotarized ad-hoc build. Right-click → Open, or for a trusted download run `xattr -dr com.apple.quarantine /Applications/MirrorPhone.app`.

**Does it run on Apple silicon?**
The source can be compiled for the host. The published asset is x86_64 and may run through Rosetta, without a promise that performance is identical.

## License and credits

MIT. Original project Copyright © 2026 az-13. MirrorPhone’s source changes and documentation are distributed under the same MIT terms. The full upstream license is preserved in [LICENSE](LICENSE).

- [az-13/mirrorcord](https://github.com/az-13/mirrorcord): upstream app and device-protocol implementation.
- [doronz88/pymobiledevice3](https://github.com/doronz88/pymobiledevice3): Developer Disk Image tooling and community research. It is mentioned here as an optional external DDI repair tool.
