# atlas-133-frequencyshifter

**Sideband prism** · Shift frequencies along a drawn trajectory.

![Atlas 133 Sideband prism Flight Deck CLAP editor with Shift, Range, Sweep and Blend controls](docs/screenshot.png)

[More in Modulation and pitch](https://github.com/offlineartisan/gedk-atlas#modulation-and-pitch) · [Browse all 150 plugins](https://github.com/offlineartisan/gedk-atlas)

## Background

Built from [Speechrezz/FrequencyShifter](https://github.com/Speechrezz/FrequencyShifter) (MIT) as a real-time stereo CLAP plugin (Audio Effect) with an embedded software-rendered Flight Deck UI, ported to pure Rust DSP using [GEDK](https://github.com/offlineartisan/gedk).

Upstream project description — Minimal linear frequency shifter using Signalsmith's IIR Hilbert filter for Bode sidebands

## Download (Linux & macOS CLAP)

Prebuilt CLAP binaries are published on the [Releases](https://github.com/offlineartisan/atlas-133-frequencyshifter/releases) page:

- **Linux (`x86_64`)**: `atlas-133-frequencyshifter-linux-x86_64.clap.tar.gz` — extract `atlas-133-frequencyshifter.clap` to `~/.clap/`
- **macOS (`arm64`)**: `atlas-133-frequencyshifter-macos-arm64.clap.tar.gz` — extract `atlas-133-frequencyshifter.clap` bundle to `~/Library/Audio/Plug-Ins/CLAP/`

## Editor

The **Flight Deck** panel uses GEDK’s native controls. Drag vertically to adjust a macro, hold Shift for finer changes, scroll to step, or right-click to restore its default.

## Build from Source

Use Rust 1.95+ and the [Atlas build kit](https://github.com/offlineartisan/gedk-atlas/tree/6544bfecb5038a3be0ee7e4e5ea670ba800785c5/build-kit) for the matching GEDK controls, DSP and fonts. From this checkout, run

```bash
git clone --depth 1 https://github.com/offlineartisan/gedk-atlas.git ../gedk-atlas
bash ../gedk-atlas/build-kit/build.sh .
```

The native CLAP file or Apple Silicon bundle is written to `dist/`. Mac builds are ad hoc signed.

## Built With

- **[GEDK](https://github.com/offlineartisan/gedk)** — Rust audio DSP and UI toolkit
- Upstream attribution and third-party notices: [NOTICES.md](./NOTICES.md)
