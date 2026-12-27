# Flumixa Media Server

> A free, cross-platform desktop app for ingesting RTMP, mixing A/V across cameras, recording to disk, scheduling automations, and broadcasting to multiple platforms simultaneously.

[🇷🇺 На русском](./README.ru.md)

![status](https://img.shields.io/badge/status-public%20beta-orange)
![platforms](https://img.shields.io/badge/platforms-macOS%20%7C%20Windows%20%7C%20Linux-blue)
![price](https://img.shields.io/badge/price-free%20during%20beta-brightgreen)

---

## ⚠️ Public Beta

FMS is in **early public beta**. The core feature set works end-to-end, but you should expect rough edges, occasional crashes, and breaking changes between versions. Production use is at your own risk — please test your stream pipeline before your event.

If something breaks, [open an issue](https://github.com/flumixa/fms/issues/new/choose) with redacted log excerpts and steps to reproduce. We respond within a few days.

---

## What it does

- **Multiple inputs** — accept RTMP from OBS / hardware encoders / mobile, or play back local media files in a loop.
- **A/V mixer** — pair video from one source with audio from another, with optional offset for lip-sync.
- **Recording** — capture any source or mix to disk (MP4) with one click. Set a custom output folder.
- **Scheduler** — automate recordings and broadcasts (one-shot or weekly).
- **Multi-destination broadcasting** — push the same stream to YouTube, Twitch, Kick, Restream, or any custom RTMP endpoint, all at once.
- **LAN preview** — flip a switch and stream a low-latency HLS feed to nearby phones / iPads / second computers via QR code. Useful for monitor stations or teleprompters.
- **Light/dark theme**, EN/RU UI.

## System requirements

| Platform | Version / build baseline | Notes |
|---|---|---|
| macOS | macOS 15 recommended | Apple silicon (arm64) only. The bundled FFmpeg and Homebrew libraries are built on macOS 15; earlier macOS versions have not been verified for this beta. |
| Windows | Windows 10 / 11 | x64. The ZIP includes the .NET runtime. |
| Linux | Debian 13 | x64 (amd64). Requires GTK 4 and GStreamer. This beta is built on Debian 13; other distributions have not been verified. |

Archive sizes vary by platform. Leave additional disk space for extracted files and recordings.

## Installation

Download the native archives for [v0.3.0-beta.4](https://github.com/flumixa/fms/releases/tag/v0.3.0-beta.4):

| Platform | Download |
|---|---|
| macOS (Apple silicon) | [FlumixaMediaServer-macos-native-arm64.tar.gz](https://github.com/flumixa/fms/releases/download/v0.3.0-beta.4/FlumixaMediaServer-macos-native-arm64.tar.gz) |
| Windows (x64) | [FlumixaMediaServer-windows-native-amd64.zip](https://github.com/flumixa/fms/releases/download/v0.3.0-beta.4/FlumixaMediaServer-windows-native-amd64.zip) |
| Linux (x64) | [FlumixaMediaServer-linux-native-amd64.tar.gz](https://github.com/flumixa/fms/releases/download/v0.3.0-beta.4/FlumixaMediaServer-linux-native-amd64.tar.gz) |

GitHub’s automatically generated “Source code” ZIP and tar.gz contain this public release and issue-tracker repository, not the desktop application.

### macOS

1. Download and extract the macOS archive.
2. Move the extracted `FlumixaMac.app` (displayed as Flumixa Media Server) to `/Applications`.
3. Open the application.

This beta is not signed or notarized. macOS may prevent it from opening. See [Apple’s guidance on opening apps safely](https://support.apple.com/en-us/102445). If macOS reports that the app is damaged or modified, do not bypass the warning: verify the archive checksum, download a fresh copy from the official release if needed, and report the exact message and macOS version if it persists.

### Windows

1. Extract the **entire** Windows ZIP into a folder.
2. Run `FlumixaMediaServer.exe` from that folder. A separate .NET Desktop Runtime installation is not needed.

The beta is not code-signed yet. If Windows displays a SmartScreen warning, verify the download and its checksum before deciding whether to proceed. Report an unexpected warning rather than disabling protection.

### Linux

On Debian 13, install the native runtime dependencies including the GTK 4 GStreamer sink for HLS preview:

```bash
sudo apt update
sudo apt install libgtk-4-1 libgstreamer1.0-0 libgstreamer-plugins-base1.0-0 \
  gstreamer1.0-gtk4 gstreamer1.0-plugins-base gstreamer1.0-plugins-good \
  gstreamer1.0-plugins-bad gstreamer1.0-libav
```

From the directory containing the downloaded archive:

```bash
mkdir FlumixaMediaServer
tar -xzf FlumixaMediaServer-linux-native-amd64.tar.gz -C FlumixaMediaServer
cd FlumixaMediaServer
./FlumixaMediaServer
```

Keep the `sidecar/` directory next to the executable. The archive places both at its root, so use a new, empty destination directory. Other distributions may have different package names or library versions.

### Verify the download

The release lists these SHA-256 hashes for the native archives:

| Archive | SHA-256 |
|---|---|
| `FlumixaMediaServer-macos-native-arm64.tar.gz` | `c7f8bbbe26bf9d4af43c3242d4d35cd8bf81c1ae8f28df1183efa9452aec66c8` |
| `FlumixaMediaServer-windows-native-amd64.zip` | `c102cac8384b10908213f0606b3d9e979f76317952ad167d6f59e2ca1b5ae813` |
| `FlumixaMediaServer-linux-native-amd64.tar.gz` | `c414de12bb0cf41da894647a6fdb42e2db6364e12c5f8f00e8628451246828a3` |

Compare the result of `shasum -a 256 FlumixaMediaServer-macos-native-arm64.tar.gz` on macOS, `sha256sum FlumixaMediaServer-linux-native-amd64.tar.gz` on Linux, or `Get-FileHash -Algorithm SHA256 FlumixaMediaServer-windows-native-amd64.zip` in PowerShell with the corresponding digest. A matching hash verifies the downloaded bytes against the published release, not the developer signature or notarization.

## Quick start

1. Add a source: **Sources → Add source** → name it, pick mode (RTMP ingest or local file).
2. For RTMP: copy the publish URL into OBS (`Settings → Stream → Custom`) and start streaming. Source goes live in the FMS preview within ~3 seconds.
3. Add a destination: **Destinations → Add destination** → pick YouTube/Twitch/etc., paste your stream key.
4. Hit **Go live** in the top bar.

The local streaming daemon writes its log to (default locations):
- macOS: `~/Library/Application Support/Flumixa/flumixad.log`
- Windows: `%AppData%\Flumixa\flumixad.log`
- Linux: `$XDG_CONFIG_HOME/Flumixa/flumixad.log` (or `~/.config/Flumixa/flumixad.log` by default)

Share only the relevant excerpt when reporting issues. Remove stream keys, passwords, authorization tokens, private RTMP URLs, private endpoints and personal information before posting logs, screenshots or recordings.

## Pricing & licensing

**During public beta — fully free, no limits.**

FMS will eventually move to a freemium model. The free tier will retain the core mixing/streaming/recording capabilities. Pro features under consideration: cloud relay, advanced scheduling, transcoding presets, monitoring dashboard, multi-machine sync. Pricing TBD.

The binaries are distributed under a proprietary license — redistribution and reverse-engineering are not permitted. The source code lives in a private repository; this GitHub repo only hosts releases and the issue tracker.

Linked open-source projects are listed in the in-app **About** dialog with their licenses.

## Reporting issues

[**Open a new issue**](https://github.com/flumixa/fms/issues/new/choose) — there are templates for bug reports and feature requests.

For bugs, please include:
- OS + version (`uname -a` on macOS/Linux, `winver` on Windows)
- FMS version (visible in the About dialog)
- Steps to reproduce
- Relevant, redacted excerpt of `flumixad.log` (path above)

## Roadmap

Near-term (next few releases):
- macOS code signing + notarization
- Universal macOS binary (Intel + Apple Silicon)
- Windows NSIS installer with Start Menu entry
- In-app update notifier

Mid-term:
- Cloud relay tier (paid)
- Audio-only output mode for podcast workflows
- Stream key health-check before going live
- VOD post-recording auto-upload

Have something specific you need? Open a feature request — early adopters shape what gets built first.

## Tech stack

Built on top of excellent open-source projects:

- Native desktop interfaces: SwiftUI on macOS, WPF (.NET 8) on Windows, and GTK 4 (Go) on Linux
- Local Go daemon (`flumixad`) with Flumixa Core, based on [datarhei Core](https://github.com/datarhei/core)
- [FFmpeg](https://ffmpeg.org) — encoding, decoding, multiplexing and streaming
- Native HLS previews: AVPlayer on macOS, LibVLCSharp on Windows, GStreamer on Linux

---

© 2026 Alexander Sharapov. All rights reserved.
