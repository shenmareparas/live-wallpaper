<!-- markdownlint-disable MD033 MD041 -->
<p align="center">
  <img alt="Live Wallpaper App Icon" src="https://raw.githubusercontent.com/shenmareparas/live-wallpaper/master/Resources/App%20Icon.png" width="128"/>
</p>

<!-- markdownlint-disable MD033 MD041 -->
<p align="center">
  <a href="https://apple.com/macos"><img src="https://img.shields.io/badge/macOS-14.0%2B-000000?logo=apple&logoColor=white" alt="macOS 14.0+"/></a>
  <a href="https://swift.org"><img src="https://img.shields.io/badge/Swift-6.0%2B-FA7343?logo=swift&logoColor=white" alt="Swift 6.0+"/></a>
  <a href="https://github.com/shenmareparas/live-wallpaper/raw/master/Live%20Wallpaper.dmg"><img src="https://img.shields.io/badge/Download-DMG-007AFF?logo=apple&logoColor=white" alt="Download DMG"/></a>
</p>
<!-- markdownlint-enable MD033 MD041 -->

# Live Wallpaper

A lightweight, native macOS menu bar app for playing hardware-accelerated video wallpapers on your desktop and lock screen.

---

## Overview

Live Wallpaper renders looping, audio-free HEVC videos behind your desktop icons using AppKit and AVFoundation, while syncing with the native macOS wallpaper store so your selected video also appears on the lock screen.

It runs as a menu bar utility with low resource overhead: playback automatically pauses when your desktop is covered by full-screen/maximized windows or when Low Power Mode is enabled, and tears down hardware decoders before system sleep to avoid lock screen contention.

## Features

- **Desktop & Lock Screen Sync**: Registers wallpapers in `~/Library/Application Support/com.apple.wallpaper/aerials/manifest/entries.json` so they persist across reboots and appear in System Settings.
- **Multi-Monitor Support**: Tracks `NSScreen.screens` for display additions, removals, and resolution changes, rendering synchronized windows per display.
- **Gapless Looping**: Uses `AVQueuePlayer`, `AVPlayerLooper`, and video-only `AVMutableComposition` tracks to loop without end-of-file seek stutter.
- **Unlock Crossfade**: Displays a cached first-frame thumbnail layer while the video player initializes on unlock, then dissolves to live playback to avoid black flashes.
- **Occlusion & Power Saving**: Polls on-screen window bounds (`kCGWindowListOptionOnScreenOnly`) to pause playback when the desktop is occluded, and respects `ProcessInfo.processInfo.isLowPowerModeEnabled`.
- **Built-in YouTube Downloader**: Bundles a standalone `arm64` `yt-dlp` binary to download, strip audio, transcode to HEVC, and import videos directly from a URL.
- **Drag-and-Drop Import**: Supports `.mp4`, `.mov`, `.m4v`, `.webm`, `.avi`, and `.mkv` files, transcoding non-HEVC sources in the background.
- **Playback Controls**: Configurable playback speed (`0.5x`–`2.0x`), crossfade duration (`0.1s`–`1.2s`), and scheduled auto-shuffle intervals.

## Installation

### Download

Download the latest [`Live Wallpaper.dmg`](https://github.com/shenmareparas/live-wallpaper/raw/master/Live%20Wallpaper.dmg) and drag `LiveWallpaper.app` into `/Applications`.

> [!NOTE]
> Because the app is not notarized with an Apple Developer ID, macOS Gatekeeper will block it on first launch. To open it:
>
> 1. Open **System Settings > Privacy & Security** and click **Open Anyway** next to the `LiveWallpaper` notice, or
> 2. Remove the quarantine attribute via Terminal:
>
>    ```bash
>    xattr -cr /Applications/LiveWallpaper.app
>    ```

### Build from Source

**Requirements:**

- macOS 14.0+
- Xcode 15.0+ or Apple Command Line Tools (`swiftc` 6.0+)
- `ffmpeg` *(optional, fallback transcoding)*

```bash
git clone https://github.com/shenmareparas/live-wallpaper.git
cd live-wallpaper
./build.sh
open LiveWallpaper.app
```

To package a `.dmg` installer:

```bash
./make_dmg.sh
```

## Architecture

### Desktop Window Layering

Each connected `NSScreen` gets a borderless `NSWindow` positioned at `kCGDesktopWindowLevel`, behind desktop icons and above the static system wallpaper:

```swift
self.level = NSWindow.Level(rawValue: Int(CGWindowLevelForKey(.desktopWindow)))
self.collectionBehavior = [.canJoinAllSpaces, .stationary, .ignoresCycle, .canJoinAllApplications]
self.ignoresMouseEvents = true
```

### Sleep & Lock Screen Lifecycle

To prevent VideoToolbox decoder contention with `WallpaperAgent` on the lock screen:

```text
System Sleep / Lock
  └─ NSWorkspace.willSleepNotification
       └─ WallpaperWindow.tearDown() (pauses player, unbinds AVPlayerLayer, clears item)

Screen Unlock
  └─ com.apple.screenIsUnlocked
       └─ Recreate WallpaperWindow (alpha = 0)
            ├─ Mount cached first-frame thumbnail CALayer
            ├─ Set alpha = 1.0
            ├─ Start AVQueuePlayer underneath
            └─ Fade out thumbnail layer (0.7s)
```

### Project Layout

```text
Sources/
├── App/        # App entry point, NSStatusItem, sleep/lock observers, shuffle timer
├── Engine/     # WallpaperWindow, AVPlayerLayer management, occlusion & crossfade
├── Models/     # WallpaperItem, EngineState
├── Services/   # WallpaperStoreService, VideoTranscodeService, YouTubeDownloaderService, ThumbnailService
└── Views/      # SwiftUI NavigationSplitView, Dashboard, Library, Settings, About
Resources/      # Info.plist, entitlements, icons, bundled arm64 yt-dlp
scripts/        # build.sh, make_dmg.sh, download_ytdlp.sh
dmg_maker/      # Swift package for DMG packaging
```

## Configuration

User preferences are stored in `UserDefaults` / `@AppStorage`:

| Key | Type | Default | Description |
| --- | --- | --- | --- |
| `videoPath` | `String` | `""` | Path to the active video in Application Support |
| `playbackSpeed` | `Double` | `1.0` | Playback rate multiplier (`0.5`–`2.0`) |
| `transitionDuration` | `Double` | `0.5` | Crossfade duration in seconds |
| `shuffleEnabled` | `Bool` | `false` | Enables scheduled wallpaper rotation |
| `shuffleInterval` | `Double` | `300.0` | Shuffle interval in seconds |
| `youtubeURLs` | `[String: String]` | `[:]` | Maps local filenames to source YouTube URLs |

## Contributing

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/my-change`)
3. Commit your changes (`git commit -m 'Add my change'`)
4. Push to the branch (`git push origin feature/my-change`)
5. Open a Pull Request
