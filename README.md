# atlas-061-fftapedelay

**Oxide echo** · Crossfade moving heads for tape-style echo.

![Atlas 061 Oxide echo CLAP editor with Drive, Wow, Regen and Blend controls](docs/screenshot.png)

[More in Delay and echo](https://github.com/offlineartisan/gedk-atlas#delay-and-echo) · [Browse all 150 plugins](https://github.com/offlineartisan/gedk-atlas)

## Background

Built from [ffAudio/ffTapeDelay](https://github.com/ffAudio/ffTapeDelay) (BSD-3-Clause) as a real-time stereo CLAP plugin (Audio Effect) with an embedded software-rendered Arcade Phosphor UI, ported to pure Rust DSP using [GEDK](https://github.com/offlineartisan/gedk).

Upstream project description — Lightweight tape delay plugin

## Download (Linux & macOS CLAP)

Prebuilt CLAP binaries are published on the [Releases](https://github.com/offlineartisan/atlas-061-fftapedelay/releases) page:

- **Linux (`x86_64`)**: `atlas-061-fftapedelay-linux-x86_64.clap.tar.gz` — extract `atlas-061-fftapedelay.clap` to `~/.clap/`
- **macOS (`arm64`)**: `atlas-061-fftapedelay-macos-arm64.clap.tar.gz` — extract `atlas-061-fftapedelay.clap` bundle to `~/Library/Audio/Plug-Ins/CLAP/`

## Build from Source

Requires Rust (edition 2024) and [GEDK](https://github.com/offlineartisan/gedk):

```bash
ATLAS_DEVICE_ID=61 cargo build --release --no-default-features --features clap
```

On Linux, copy `target/release/libatlas_061_fftapedelay.so` to `atlas-061-fftapedelay.clap`.
On macOS, package `target/release/libatlas_061_fftapedelay.dylib` into `atlas-061-fftapedelay.clap/Contents/MacOS/atlas-061-fftapedelay`.

## Built With

- **[GEDK](https://github.com/offlineartisan/gedk)** — Rust audio DSP and UI toolkit
- Upstream attribution and third-party notices: [NOTICES.md](./NOTICES.md)
