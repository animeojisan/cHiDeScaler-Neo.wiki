# Adding Custom Filters

[English](Home) | [日本語](ja-Adding-Custom-Filters)

Neo supports both **built-in filters** and **external data that users add to designated folders**.

CRT Beam Simulator-Neo is a built-in Neo filter.

Retro Crisis GDV-NTSC is an example of external data: the user downloads Libretro preset data and places it under Neo's `slangp/` directory.

## Adding GLSL shaders and ONNX models

You can add ONNX AI models and **mpv-compatible GLSL shaders** to Neo. Most GLSL written for mpv works as is.

![shaders and models folders](images/folders-shaders-models.png)

### GLSL: the `shaders` folder

1. Copy the GLSL you want to add, **including its folder**, into Neo's `shaders` folder (for example, copy mpv's `CuNNy` folder as is).
2. Open **+ Add Filter** in Neo; the folder is recognized and its shaders appear in the list.

### ONNX: the `models` folder

1. Create a folder with any name in Neo's `models` folder.
2. Put your ONNX files in it. You can organize them into subfolders.
3. Open **+ Add Filter**; the ONNX models are listed under the folder name you created.

The filter list is re-read every time you open it, so **no restart is needed**.

> ONNX models must match what Neo expects in graph structure, inputs/outputs, scale factor, precision and model type. Typical image upscaling models (one RGB input, one output) usually work.

```text
cHiDeScaler-Neo/
├─ shaders/
│  └─ CuNNy/          ← copy GLSL with its folder
└─ models/
   └─ MyModels/       ← create a folder with any name and put ONNX in it
      └─ 2x_example.onnx
```

## External Libretro `.slangp` presets

Neo has a dedicated external Libretro preset area:

```text
slangp/
```

Neo recursively scans `.slangp` entry points under this directory. Referenced `.slang` files, LUTs, includes and other dependencies are loaded by the preset rather than being shown as separate filters.

A representative example is **Retro Crisis GDV-NTSC**:

→ [Detailed Retro Crisis GDV-NTSC installation guide](Retro-Crisis-GDV-NTSC)

Basic layout:

```text
cHiDeScaler-Neo/
└─ slangp/
   ├─ shaders_slang/
   └─ retro crisis/
```

The exact directory structure matters because `.slangp` presets can use relative references.

## Licensing

Technical compatibility does not automatically grant redistribution rights. Check the original license before bundling third-party models, shaders, preset packs, LUTs or runtimes with Neo.
