# Changelog

All notable changes to Nico Karaoke are recorded here. The format follows
[Keep a Changelog](https://keepachangelog.com/en/1.1.0/) and the project uses
[Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [1.2.2] - 2026-12-31

### Security

- Updated `zbus` to 5.19.2 to fix RUSTSEC-2026-0724, where a message with an
  unknown header field could cut a program off from D-Bus.
- Updated `serde_json` to 1.0.157 for RUSTSEC-2026-0649 and RUSTSEC-2026-0650,
  `cookie` to 0.18.3 for RUSTSEC-2026-0594, and `serde` to 1.0.230.
- Updated the web dev toolchain with `cross-spawn` 7.1.2 and `minimatch`
  11.0.11 for their advisories.
- Refreshed `.cargo/audit.toml`; the remaining ignored advisories are still
  blocked upstream.

## [1.2.1] - 2026-11-22

### Security

- Updated `time`, `url`, and the `plist`/`quick-xml` dependency chain to patched
  releases after a `cargo audit` run.
- Added a dependency audit job to CI, including a weekly scheduled run.
- Documented the remaining upstream-blocked `zip` and `glib` advisories in
  `.cargo/audit.toml`; they cannot be fixed until Tauri/GTK updates.

### Changed

- Raised the minimum supported Rust version to 1.88, required by the patched
  `time` and `plist` releases.
- Collapsed nested conditionals flagged by current Clippy. No functional
  change.

## [1.2.0] - 2026-11-19

### Added

- A red accent palette with matching reel-to-reel artwork on the idle screen.
- Library filters for Synced, Needs timing, and My edits, plus sorting by last update, title,
  or artist. Both choices are remembered on this device.

### Changed

- The library marks the current song with a **Now playing** badge and extra spacing instead of
  repeating "playing" in its metadata.
- A track without lyrics no longer gets a duplicate card in the library; the **New lyrics**
  button in the header is the single place to start.
- Lyric text scales with the window height as well as its width, so large and ultrawide displays
  no longer cap it at a small size.

### Fixed

- The lyric fill no longer cuts the bottom of descenders such as “y” when a font's line metrics
  are taller than its line box.

## [1.1.0] - 2026-11-14

### Added

- Signed in-app updates: the Settings panel shows the installed version, checks GitHub
  Releases, and installs an update only after confirmation. An available update adds a badge
  to the gear and a startup toast.
- A Settings panel behind a gear on the idle screen, the player, and the Studio for choosing
  the accent colour. The idle accent dots moved into it; the language switch stays on the idle
  screen.

### Changed

- Linux releases are AppImages and Windows releases are per-user NSIS installers, replacing
  the portable archives. Both are signed for the updater; package-managed builds are not
  offered yet.

### Fixed

- Create lyrics when a track's lookup found nothing: the Library now offers **New lyrics** and
  a card for the current track, opening an unsaved Studio document bound to that track.
- Recognise a credit inside a video title such as `Artist - Song` or
  `Artist - Song (Official Video)` when matching a playing track to saved lyrics, so one song
  keeps one library record across YouTube and YouTube Music. The library keeps one record per
  artist and title; existing duplicates are not merged.
- Retry the lyrics lookup with the performer read from the title when the normal query finds
  nothing, so videos from label or re-upload channels such as Out Of Line Music or Sindhu
  World find their LRCLIB entry.

## [1.0.0] - 2026-11-13

First public release of the Rust and Tauri rewrite.

### Added

- Synchronised lyrics for the song playing in another application, with the active line
  filling as playback advances and wrapped lines filling in visual reading order.
- MPRIS support on Linux and SMTC support on Windows, including player discovery, selection,
  play, pause, and seek where the player supports it.
- LRCLIB lookup with a local search ladder, plus a searchable library of saved `.lrc` and
  `.json` records.
- A Studio for correcting text and timing, with tap mode, raw LRC editing, nudging, and
  restoring the saved original.
- Five accent palettes with matching vintage instrument artwork on the idle screen. The choice
  is remembered and applies to the player, library, and Studio.
- English and Dutch interface, with a persisted language choice.
- Localhost-only server with `Host` and `Origin` validation, a self-only content security
  policy, atomic library writes, and no telemetry or audio capture.
- Portable, self-contained desktop builds for Linux x86_64 and Windows x86_64. The frontend is
  embedded in the executable; no separate web folder is required.

### Known limitations

- The Windows executable is not code-signed, so SmartScreen may show a warning.
- The builds are portable archives, not installers, and there is no automatic update.
- The Linux build is made on Ubuntu 24.04 and needs WebKitGTK 4.1, GTK 3, libsoup 3, and
  librsvg at runtime.
- Only x86_64 Linux and Windows are built. macOS is not released.

[1.1.0]: https://github.com/nico-m-dev/nico-karaoke/releases/tag/v1.1.0
[1.0.0]: https://github.com/nico-m-dev/nico-karaoke/releases/tag/v1.0.0
