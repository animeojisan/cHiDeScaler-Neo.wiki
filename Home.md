# cHiDeScaler-Neo Wiki

[English](Home) | [日本語](ja-Home)

![cHiDeScaler-Neo](images/hero.jpg)

**cHiDeScaler-Neo (Neo)** is a portable Windows app that captures any PC window in real time and shows it with AI upscaling, denoising and frame interpolation applied. Streaming video, media players, games, visual novels: if it is in a window, Neo can enhance it.

There is nothing to install. Extract the ZIP and run `cHiDeScaler-Neo.exe`.

---

## New here?

| Step | What to do | Page |
|---|---|---|
| 1 | Download from Releases (which files? → [Download Guide](Download-Guide)), extract, launch | [Getting Started](Getting-Started) |
| 2 | Click the window you want to enhance → pick a preset → **Scale** | [Getting Started](Getting-Started#basic-usage) |
| 3 | Better quality: choose the capture size and the preset | [Upscaling](Upscaling) |
| 4 | Smoother motion: frame interpolation (NeoRIFE) and Boost | [Frame Interpolation](Frame-Interpolation) |
| 5 | More speed: add the backend pack for your GPU | [ONNX Backends and Optional Packs](ONNX-Backends) |

> The setting that affects image quality most is the **capture size**. Read [Upscaling](Upscaling#capture-size-decides-the-quality) before you start picking filters.

---

## Documentation

### Start here
- [Getting Started](Getting-Started) — download, launch, first scaling, updates
- [Download Guide](Download-Guide) — which ZIP files you need for your GPU
- [Interface and Controls](Interface-and-Controls) — every GUI item, the control panel, stats, shortcuts
- [Custom Languages](Custom-Languages)

### Image quality
- [Filters and Presets](Filters-and-Presets) — the standard presets, making your own
- [Built-in ONNX Filters](Built-in-ONNX-Filters) — AnimeJaNai, cHiDeNoise, S-VideoNeo, ToHeart 35mm, NeoRIFE and more
- [Built-in GLSL Filters](Built-in-GLSL-Filters) — Anime4K, FSRCNNX, sharpening, deinterlacing, Pixel-Perfect and more
- [Upscaling](Upscaling) — capture size, 4K monitors, a worked example
- [Frame Interpolation](Frame-Interpolation) — NeoRIFE, DRBA, Boost, output fps
- [Aspect Ratio and Crop](Aspect-Ratio-and-Crop)
- [Adding Custom Filters](Adding-Custom-Filters) — ONNX / mpv-compatible GLSL / `.slangp`
- [CRT Beam Simulator-Neo](CRT-Beam-Simulator)
- [Installing Retro Crisis GDV-NTSC](Retro-Crisis-GDV-NTSC)

### Speed and stability
- [ONNX Backends and Optional Packs](ONNX-Backends) — NeoRTX / NeoAMD / NeoARC / TensorRT / DirectML / MVUtensils-Neo / DLSSNR
- [GPU Selection and Vulkan](GPU-Selection-and-Vulkan)
- [Performance Tips](Performance-Tips)

### Help
- [Troubleshooting](Troubleshooting)
- [FAQ](FAQ)
- [Known Limitations](Known-Limitations)
- [Build from Source](Build-from-Source)
- [Credits and Licenses](Credits-and-Licenses)

---

## Features

**Capture and display**
- Captures windows with Windows Graphics Capture (WGC) and shows them fullscreen or in a window
- Capture size, aspect correction and crop (all can be saved in presets)
- The source window stays fully usable with the mouse while Neo is scaling

**Filters**
- A filter chain where GLSL and ONNX filters can be stacked in any order, saved as presets
- Ships with AnimeJaNai, Anime4K, FSRCNNX, cHiDeNoise, S-VideoNeo, ToHeart 35mm, TemporalFix and more
- Add your own ONNX models, mpv-compatible GLSL shaders and Libretro / RetroArch `.slangp` presets
- CRT Beam Simulator-Neo built in

**Frame interpolation**
- NeoRIFE (standard / S / XS / 1.0) and DRBA; x2, x2.5 and x3 to x15
- **Boost** makes high-factor interpolation much faster

**Backends**
- Standard: DirectML (works on any GPU)
- Optional packs: **NeoRTX** (GeForce RTX 30/40/50), **NeoAMD** (Radeon RX 9000), **NeoARC** (Intel Arc A/B), TensorRT
- Optional filters: MVUtensils-Neo (temporal denoising), DLSSNR (RTX 50, experimental)

**Other**
- FPS cap, duplicate reduction, smooth pacing, VSync, load detection
- Mini / Basic / Full GUI, 9 languages, portable settings

> **About HDR:** Neo processes and outputs SDR. HDR video is converted to SDR with HDR highlight protection.

---

## Links

- [GitHub repository](https://github.com/animeojisan/cHiDeScaler-Neo)
- [Releases (download the latest version)](https://github.com/animeojisan/cHiDeScaler-Neo/releases)
- [Issues](https://github.com/animeojisan/cHiDeScaler-Neo/issues) / [Discussions](https://github.com/animeojisan/cHiDeScaler-Neo/discussions)
- [Author's blog (Japanese)](https://hddvddegogo.livedoor.blog/)

This wiki describes v1.0.0. It is written to stay valid across small updates; if an item or behavior differs in your version, check the release notes as well.
