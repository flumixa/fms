# Changelog

All notable changes to Flumixa Media Server will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/).
Versions follow [Semantic Versioning](https://semver.org/) — pre-1.0 builds may
break across minor versions.

## [Unreleased]

## [0.2.1] — 2026-05-07

### Added
- Bilingual public README (EN/RU) and CHANGELOG for the GitHub mirror repo.
- Bootstrap "Starting up…" splash; child views now wait for backend
  readiness instead of flashing "service not ready" toasts on first open.

### Changed
- Releases automatically mirror from GitLab CI to a public
  `github.com/flumixa/fms` GitHub Release (downloads no longer require a
  GitLab login).

### Fixed
- macOS bundle now ships every Homebrew-linked dylib alongside ffmpeg
  via dylibbundler, so the binary runs on machines without Homebrew.
- Self-hosted runner no longer reuses a stale `build/ffmpeg/` cache
  between jobs.
- Shutdown bounded to 3 seconds — macOS no longer offers to "send a
  report to Apple" when the app is closing.
- Startup waits actively for the core HTTP API (poll up to 10s) instead
  of a fixed sleep.
- Surfaced the real backend startup error (port conflict, missing
  ffmpeg, etc.) instead of opaque generic message.

## [0.2.0] — 2026-05-06

### Added
- File logging at `<userDataDir>/app.log` so startup failures don't
  vanish into a sunk stderr on production builds.
- `GetStartupError()` API exposes the in-memory startup error to the
  frontend.

### Changed
- App icon switched from the default Wails W to the Flumixa logo.

### Fixed
- Linux build uses `webkit2gtk-4.1` via .pc symlinks (4.0 dropped from
  Debian bookworm point releases).
- Windows job installs Git via Chocolatey so `bash` is on PATH for the
  ffmpeg fetch hook.

## [0.1.x] — 2026-05-01..06

Initial cross-platform CI rollout. Most 0.1.x tags are diagnostic
iterations of the build pipeline; v0.2.0 is the first build that
actually launched on a clean macOS / Windows machine.

Highlights from the 0.1 series:
- Local file sources (RTMP loop) with play/pause/seek transport.
- Multi-source, multi-destination streaming.
- A/V mixer, recording, scheduler, LAN preview share.
- Light/dark theme, EN/RU UI.
- macOS Apple Silicon, Windows x64, Linux amd64 builds.
