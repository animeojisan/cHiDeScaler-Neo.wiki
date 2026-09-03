# Adding Custom Filters

[English](Home) | [日本語](ja-Adding-Custom-Filters)

Neo is designed so that users can extend the available processing without recompiling the application.

## GLSL shaders

Neo supports mpv-compatible GLSL shaders.

The normal shader tree is under:

```text
shaders/
```

Subfolders can be used to organize filters by purpose, for example CRT, denoise, sharpen, resize, and deinterlace.

A compatible shader discovered by Neo can appear in the filter picker.

### External CRT Beam example

The dedicated external Beam filter uses:

```text
shaders/CRT/CRT Beam Simulator-Neo.glsl
```

See [External CRT Beam Simulator](External-CRT-Beam-Simulator).

## ONNX models

Compatible ONNX models can be added to Neo's model structure and used by the generic ONNX discovery/registration path.

Model compatibility depends on the graph, expected inputs/outputs, scale factor, precision, and whether Neo understands the model type.

Do not assume that every `.onnx` file found online is directly compatible.

## Retro Crisis GDV-NTSC

Neo can load the **Retro Crisis GDV-NTSC** Libretro CRT preset pack through its `.slangp` support.

1. Download and extract the Retro Crisis GDV-NTSC pack:
   - https://github.com/RetroCrisis/Retro-Crisis-GDV-NTSC
2. Copy the extracted preset pack under Neo's:

```text
slangp/
```

For example:

```text
cHiDeScaler-Neo/
└─ slangp/
   └─ retro crisis/
      ├─ 1080p Flat/
      ├─ 1080p Curved/
      ├─ 1440p Flat/
      └─ 4K Flat/
```

3. Neo also needs the complete Libretro **slang-shaders** dependency tree. Place it as:

```text
cHiDeScaler-Neo/slangp/shaders_slang/
```

You can obtain `shaders_slang` from the official Libretro `slang-shaders` package or copy RetroArch's `shaders/shaders_slang` folder.

4. Start Neo, open **Add Filter**, and select the Retro Crisis `.slangp` preset you want to use.

Only the `.slangp` entry points are shown in Neo's filter list. Referenced `.slang` shaders, LUTs, and other files are loaded automatically as dependencies.

> Keep the downloaded folder structure intact. Do not copy only a single `.slangp` file, because Retro Crisis presets use relative references to other preset/shader/LUT files.

Neo rebases the pack's `shaders_slang` references to `slangp/shaders_slang`, allowing the pack to work in Neo's portable directory structure.

## Other external shader/preset packs

Some external shader packs can include preset/entry files plus dependent shaders. Keep a pack's directory structure intact when the preset references files by relative path.

## Safety when updating

Keep custom filters separate from files you do not want overwritten. Before updating Neo, copy your custom filters and presets somewhere safe.

## Licensing

A shader or model being technically loadable by Neo does not mean it is freely redistributable. Check the license and attribution requirements before including third-party files in a public Neo package.
