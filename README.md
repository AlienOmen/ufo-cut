<p align="center">
  <img src="src/crates/concat/ui/assets/clay-ufo.png" alt="UFO Cut" width="280" />
</p>

<h1 align="center">UFO Cut</h1>
<h3 align="center">A free, local video editor for creators: Arabic, English and Spanish from the first launch.</h3>

<p align="center">
  <a href="LICENSE"><img src="https://img.shields.io/badge/License-AGPL%20v3-C8FF00?style=flat&labelColor=0A0B0A" alt="License: AGPL-3.0-or-later" /></a>
  <img src="https://img.shields.io/badge/Platform-Windows%20x86__64-ECEDE4?style=flat&labelColor=0A0B0A" alt="Windows x86_64" />
  <img src="https://img.shields.io/badge/Engine-Rust-ECEDE4?style=flat&labelColor=0A0B0A" alt="Rust engine" />
  <img src="https://img.shields.io/badge/AI%20agents-MCP%20built%20in-C8FF00?style=flat&labelColor=0A0B0A" alt="MCP built in" />
</p>

---

## What it is

UFO Cut is a video editor for Reels, Shorts, TikTok, YouTube, tutorials and ads. Everything runs on your own computer: no watermark, no account, no upload. The AI tools (captions, voices, background removal) download their models once and then work offline.

It is made by [A.L.I.E.N.](https://itsthealien.pages.dev), the studio of art director and creative director Ahmed Albadry, and it is built on [Concat](https://github.com/jub0t/Concat), the open-source Rust video editor by Jareer Abdullah and its contributors. UFO Cut keeps Concat's engine and adds its own tools, looks, templates, sounds and languages. See [`FORK.md`](FORK.md) for every change.

## Highlights

**From the engine**
- Multi-track timeline: split, trim, ripple, speed, freeze frame, magnetic snapping.
- Keyframes for position, scale, rotation, opacity, volume and effect values, with a curve editor.
- GPU effects, filters and transitions, live in the preview.
- Local auto-captions (Whisper), text-to-speech and voice cloning, background removal.
- Voice cleanup in one switch: denoise, enhance, level the loudness.
- Export H.264, HEVC and AV1, up to 4K 60 and 10-bit colour.

**Added by UFO Cut**
- **Three languages from the start.** Setup and the first launch ask for the language, and the app opens in it. Guides in Arabic, English and Spanish.
- **ALIEN creative packs:** 10 transitions, 16 moves and 10 loops in the Animate panel, 12 colour looks, 18 templates with a one-click gallery, 5 title presets.
- **Sound shelf:** UFO Cut's own sounds and music by category, plus any sound pack you drop on the machine.
- **Import from a link:** paste one or several web addresses, pick the quality (360p to best), choose the folder.
- **AI assistants connect in one line.** UFO Cut is an MCP server, so Claude and other agents can open projects, cut, title and export ([`CONNECT-AI.md`](CONNECT-AI.md)):

  ```powershell
  claude mcp add ufo-cut -- "$env:LOCALAPPDATA\Programs\UFO Cut\ufocut.exe" --mcp
  ```
- **Drop to make a lane:** drag a clip between two lanes or below the last one and a new lane appears there.
- A clay UFO welcome screen and A.L.I.E.N.'s dark theme (void black, acid green, off-white).

## Status

This branch is UFO Cut's first public version. The next version is being built and will be published here when it is ready.

UFO Cut is Windows-first: the release recipe builds Windows x86_64 only. The engine also runs on macOS and Linux from source.

## Coming in the next version

Being built now:
- **Sound Lab:** a plugin rack that hosts free VST effects, with the result baked for smooth preview and export.
- **Bigger libraries:** a 378-track music pack with mood buttons, 400+ free sound effects, sticker and picture packs.
- **More transitions:** about 90 new ones, GPU-drawn and overlay styles.
- **Local voices:** a natural text-to-speech voice and multilingual voice cloning (with a consent step), running on your own GPU or CPU.
- **Cut silences:** remove pauses from a talk in one click.

Planned next:
- **Shorts machine:** drop in a long video and get 5 to 10 short-clip suggestions, face-tracked reframing from 16:9 to 9:16, and word-by-word captions timed to each word.
- More AI audio tools: stem splitting and voice isolation.

## Built with Claude

UFO Cut is built by A.L.I.E.N. with the help of [Claude](https://www.anthropic.com/claude), Anthropic's AI, through Claude Code: planning, Rust and Slint code, translations, licence checks and testing. Claude can also drive UFO Cut itself through its built-in MCP server.

## Get it

Ready-made installers will appear on the [Releases](https://github.com/AlienOmen/ufo-cut/releases) page. Until then, build from source.

## Build from source

You need Rust 1.93 or newer, the FFmpeg 7+ development libraries, CMake and a C++ compiler.

- **Windows:** take BtbN's `win64-gpl-shared` FFmpeg build, unpack it and point `FFMPEG_DIR` at it. Visual Studio Build Tools give you the compiler.
- **macOS:** `brew install ffmpeg`
- **Linux:** your distro's FFmpeg if it is 7 or newer, otherwise a BtbN `shared` build with `FFMPEG_DIR`.

```sh
cd src
cargo run -p concat                    # the editor window
cargo build --profile app -p concat    # the shipping binary
cargo test                             # the test suite
```

The internal crate and binary names are still `concat-*`, so projects stay compatible with Concat; the shipped program is `ufocut.exe`. More in [CONTRIBUTING.md](CONTRIBUTING.md).

## Contributing

Bug reports and ideas are welcome in [Issues](https://github.com/AlienOmen/ufo-cut/issues). For translations see [TRANSLATING.md](TRANSLATING.md). Please report UFO Cut problems here, not to the Concat project.

## Credits and licence

UFO Cut is free software under the [GNU AGPL, version 3 or later](LICENSE), the same licence as Concat. Every copy, paid or free, comes with the right to get, change and share its complete source code.

Built on [Concat](https://github.com/jub0t/Concat) by Jareer Abdullah and contributors. Concat's copyright notices and [third-party notices](THIRD_PARTY_NOTICES.md) are kept as they are. "Concat" and its logo belong to the Concat project and are named here only to say what UFO Cut is based on. See [TRADEMARK.md](TRADEMARK.md) for the UFO Cut name.

Copyright concerns about anything in this repository: open an [issue](https://github.com/AlienOmen/ufo-cut/issues) and it will be handled promptly.
