# atlas-133-frequencyshifter

**Sideband prism** · Shift frequencies along a drawn trajectory.

![Atlas 133 Sideband prism CLAP editor with Shift, Range, Sweep and Blend controls](docs/screenshot.png)

[More in Modulation and pitch](https://github.com/offlineartisan/gedk-atlas#modulation-and-pitch) · [Browse all 150 plugins](https://github.com/offlineartisan/gedk-atlas)

## Background

Built from [Speechrezz/FrequencyShifter](https://github.com/Speechrezz/FrequencyShifter) (MIT) as a real-time stereo CLAP plugin (Audio Effect) with an embedded software-rendered Arcade Phosphor UI, ported to pure Rust DSP using [GEDK](https://github.com/offlineartisan/gedk).

Upstream project description — Minimal linear frequency shifter using Signalsmith's IIR Hilbert filter for Bode sidebands

## Download (Linux & macOS CLAP)

Prebuilt CLAP binaries are published on the [Releases](https://github.com/offlineartisan/atlas-133-frequencyshifter/releases) page:

- **Linux (`x86_64`)**: `atlas-133-frequencyshifter-linux-x86_64.clap.tar.gz` — extract `atlas-133-frequencyshifter.clap` to `~/.clap/`
- **macOS (`arm64`)**: `atlas-133-frequencyshifter-macos-arm64.clap.tar.gz` — extract `atlas-133-frequencyshifter.clap` bundle to `~/Library/Audio/Plug-Ins/CLAP/`

## Build from Source

Requires Rust (edition 2024) and [GEDK](https://github.com/offlineartisan/gedk):

```bash
ATLAS_DEVICE_ID=133 cargo build --release --no-default-features --features clap
```

On Linux, copy `target/release/libatlas_133_frequencyshifter.so` to `atlas-133-frequencyshifter.clap`.
On macOS, package `target/release/libatlas_133_frequencyshifter.dylib` into `atlas-133-frequencyshifter.clap/Contents/MacOS/atlas-133-frequencyshifter`.

## Built With

- **[GEDK](https://github.com/offlineartisan/gedk)** — Rust audio DSP and UI toolkit
- Upstream attribution and third-party notices: [NOTICES.md](./NOTICES.md)
