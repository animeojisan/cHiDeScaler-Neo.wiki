# cHiDeScaler-Neo Wiki

[English](Home) | [日本語](ja-Home)

**cHiDeScaler-Neo** is a portable Windows application that captures an application window and applies real-time GLSL / ONNX video processing, including AI upscaling and frame interpolation.

## Documentation

### Start here
- [Getting Started](Getting-Started)
- [Interface and Controls](Interface-and-Controls)
- [Filters and Presets](Filters-and-Presets)

### Video processing
- [Upscaling](Upscaling)
- [Frame Interpolation](Frame-Interpolation)
- [Aspect Ratio and Crop](Aspect-Ratio-and-Crop)
- [CRT Beam Simulator-Neo](CRT-Beam-Simulator)
- [Retro Crisis GDV-NTSC installation](Retro-Crisis-GDV-NTSC)
- [Adding Custom Filters](Adding-Custom-Filters)

### Backends and performance
- [ONNX backends and optional packs](ONNX-Backends)
- [GPU Selection and Vulkan](GPU-Selection-and-Vulkan)
- [Performance Tips](Performance-Tips)

### Help
- [Troubleshooting](Troubleshooting)
- [FAQ](FAQ)
- [Known Limitations](Known-Limitations)
- [Build from Source](Build-from-Source)
- [Credits and Licenses](Credits-and-Licenses)

## Main features

- Windows Graphics Capture (WGC)
- GLSL / ONNX filter chains and presets
- User-addable ONNX models and mpv-compatible GLSL shaders
- Optional NeoRTX / NeoAMD / NeoARC backends
- DirectML ONNX backend
- Optional TensorRT backend for GeForce RTX 20 / 30 / 40 / 50 Series
- RIFE / DRBA frame interpolation (up to x15, including x2.5)
- FPS limit / duplicate-frame reduction
- Draw Stabilization / VSync / capture-resolution controls
- GPU selection
- Aspect-ratio correction and crop controls
- Multi-language GUI and portable configuration
- Built-in CRT Beam Simulator-Neo

> **HDR:** cHiDeScaler-Neo currently targets SDR video processing and output. HDR is not supported as a normal processing mode.

## Project links

- [GitHub repository](https://github.com/animeojisan/cHiDeScaler-Neo)
- [Releases](https://github.com/animeojisan/cHiDeScaler-Neo/releases)
- [Issues](https://github.com/animeojisan/cHiDeScaler-Neo/issues)

This Wiki is intentionally written so that most pages remain useful across minor releases. If a control or behavior differs in your version, also check its release notes.
