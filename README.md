# atlas-141-eurorack-grain-resonator

**Grain return** · Excite two resonators with live grains.

![Atlas 141 Grain return CLAP editor with Pitch, Feedback, Damping and Comb controls](docs/screenshot.png)

[More in Glitch and rhythm](https://github.com/offlineartisan/gedk-atlas#glitch-and-rhythm) · [Browse all 150 plugins](https://github.com/offlineartisan/gedk-atlas)

## Background

Built from [scopalaffairs/eurorack-grain-resonator](https://github.com/scopalaffairs/eurorack-grain-resonator) (Apache-2.0) as a real-time stereo CLAP plugin (Sampler / MIDI / Utility) with an embedded software-rendered Arcade Phosphor UI, ported to pure Rust DSP using [GEDK](https://github.com/offlineartisan/gedk).

Upstream project description — Eurorack-style grain resonator that records its own output and re-grains it back in a feedback loop

## Download (Linux & macOS CLAP)

Prebuilt CLAP binaries are published on the [Releases](https://github.com/offlineartisan/atlas-141-eurorack-grain-resonator/releases) page:

- **Linux (`x86_64`)**: `atlas-141-eurorack-grain-resonator-linux-x86_64.clap.tar.gz` — extract `atlas-141-eurorack-grain-resonator.clap` to `~/.clap/`
- **macOS (`arm64`)**: `atlas-141-eurorack-grain-resonator-macos-arm64.clap.tar.gz` — extract `atlas-141-eurorack-grain-resonator.clap` bundle to `~/Library/Audio/Plug-Ins/CLAP/`

## Build from Source

Requires Rust (edition 2024) and [GEDK](https://github.com/offlineartisan/gedk):

```bash
ATLAS_DEVICE_ID=141 cargo build --release --no-default-features --features clap
```

On Linux, copy `target/release/libatlas_141_eurorack_grain_resonator.so` to `atlas-141-eurorack-grain-resonator.clap`.
On macOS, package `target/release/libatlas_141_eurorack_grain_resonator.dylib` into `atlas-141-eurorack-grain-resonator.clap/Contents/MacOS/atlas-141-eurorack-grain-resonator`.

## Built With

- **[GEDK](https://github.com/offlineartisan/gedk)** — Rust audio DSP and UI toolkit
- Upstream attribution and third-party notices: [NOTICES.md](./NOTICES.md)
