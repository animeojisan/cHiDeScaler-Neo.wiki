# Filters and Presets

[English](Home) | [日本語](ja-Filters-and-Presets)

## Filter chain

Neo applies filters in the order shown in the chain. Order can materially change both image quality and performance.

Typical filter types include:

- GLSL shaders
- ONNX image-processing models
- ONNX frame interpolation
- Resize / CRT / denoise / sharpen / deband filters

Do not assume two filters are interchangeable just because they have a similar name.

## Presets

A preset stores a useful filter-chain configuration and related options. Presets are intended to make complex chains accessible without rebuilding them every time.

If you edit or create presets, keep copies of your custom `presets.json` or other custom preset data before updating Neo.

## Order matters

As a general rule:

1. Perform operations that should affect the source image before display simulation.
2. Apply AI upscaling / restoration at the stage intended by the preset.
3. Apply display-simulation filters such as CRT effects where appropriate.
4. Avoid unnecessary resize passes.

For the external CRT Beam Simulator specifically, Neo keeps the user-selected chain order; it does not silently move the Beam filter elsewhere.

## Missing filter

If a preset references a model or shader that is not present, the preset may not work as intended. Keep the files required by a preset with the Neo package or install the required external pack.
