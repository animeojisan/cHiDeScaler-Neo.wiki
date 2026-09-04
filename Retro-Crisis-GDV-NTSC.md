# Installing Retro Crisis GDV-NTSC

[English](Home) | [日本語](ja-Retro-Crisis-GDV-NTSC)

cHiDeScaler-Neo can load **external Libretro `.slangp` preset data** placed under Neo's `slangp/` folder.

**Retro Crisis GDV-NTSC** is a representative external preset pack supported by this mechanism. Unlike CRT Beam Simulator-Neo, Retro Crisis is **not bundled with Neo**: you download the preset pack and its Libretro shader dependencies yourself and place them in the required folders.

Retro Crisis GDV-NTSC is a Libretro CRT preset pack based on Guest Advanced NTSC.

## Downloads

### 1. Retro Crisis GDV-NTSC

- [Latest release](https://github.com/RetroCrisis/Retro-Crisis-GDV-NTSC/releases/latest)
- [All releases](https://github.com/RetroCrisis/Retro-Crisis-GDV-NTSC/releases)
- [Project page](https://github.com/RetroCrisis/Retro-Crisis-GDV-NTSC)

Use the **release package**, not a single `.slangp` file. The upstream project recommends deleting an old pack before installing a newer one.

### 2. Libretro slang-shaders

Retro Crisis presets depend on Libretro shader files, other presets, includes and LUTs.

- [Libretro slang-shaders repository](https://github.com/libretro/slang-shaders)
- [Download the master branch ZIP](https://github.com/libretro/slang-shaders/archive/refs/heads/master.zip)
- [Libretro shader documentation](https://docs.libretro.com/guides/shaders/)

If you already have an up-to-date RetroArch installation, you can alternatively copy its existing `shaders/shaders_slang` folder.

## Installation

### Step 1 — Open Neo's `slangp` folder

External Libretro presets belong under:

```text
cHiDeScaler-Neo/
└─ slangp/
```

Neo recursively scans `.slangp` entry points here. Referenced `.slang` shaders, LUTs and include files are dependencies and are not shown as separate filter entries.

### Step 2 — Extract Libretro `slang-shaders`

Extract the Libretro ZIP. The GitHub master ZIP is normally extracted as:

```text
slang-shaders-master
```

### Step 3 — Rename the folder

**Rename this folder before placing it in Neo:**

```text
slang-shaders-master
```

→

```text
shaders_slang
```

Then place the whole renamed folder at:

```text
cHiDeScaler-Neo/slangp/shaders_slang/
```

Correct:

```text
cHiDeScaler-Neo/
└─ slangp/
   └─ shaders_slang/
      ├─ crt/
      ├─ ntsc/
      ├─ presets/
      ├─ include/
      ├─ misc/
      └─ ...
```

Incorrect:

```text
slangp/slang-shaders-master/
```

The folder name **`shaders_slang` is important** because Retro Crisis presets refer to dependencies through paths containing `shaders_slang`.

If using RetroArch's copy, copy:

```text
RetroArch/shaders/shaders_slang/
```

to:

```text
cHiDeScaler-Neo/slangp/shaders_slang/
```

### Step 4 — Extract Retro Crisis

Extract the Retro Crisis release package and locate the folder:

```text
retro crisis
```

Inside it are the resolution/display-style preset folders.

### Step 5 — Copy the entire `retro crisis` folder

Copy the whole folder without flattening or rearranging its contents:

```text
cHiDeScaler-Neo/slangp/retro crisis/
```

Typical final layout:

```text
cHiDeScaler-Neo/
└─ slangp/
   ├─ shaders_slang/
   │  ├─ crt/
   │  ├─ ntsc/
   │  ├─ presets/
   │  ├─ include/
   │  └─ ...
   │
   └─ retro crisis/
      ├─ 1080p Flat/
      ├─ 1080p Curved/
      ├─ 1440p Flat/
      ├─ 4K Flat/
      └─ ...
```

The exact subfolders can change between Retro Crisis releases. Preserve the directory structure supplied by the pack.

### Step 6 — Start Neo

Open **Add Filter**. Neo recursively scans `.slangp` files under `slangp/`, and Retro Crisis presets should appear as **SLANGP** filter entries.

Only `.slangp` entry points are listed. Their referenced `.slang` shaders, other `.slangp` presets, LUTs and includes are loaded automatically.

## Why both folders are required

A Retro Crisis `.slangp` preset is not necessarily self-contained. It can reference other files through relative paths.

Neo supports this portable structure by resolving `shaders_slang` references against:

```text
cHiDeScaler-Neo/slangp/shaders_slang/
```

That is why `slang-shaders-master` must be renamed to **`shaders_slang`**.

## Updating Retro Crisis

1. Close Neo.
2. Delete the old `slangp/retro crisis/`.
3. Extract the new Retro Crisis release.
4. Copy the new complete `retro crisis` folder back under `slangp/`.
5. If a dependency has changed, update `slangp/shaders_slang/` as well.

## Troubleshooting

If the presets do not appear, verify that `.slangp` files exist somewhere below:

```text
slangp/retro crisis/
```

If they appear but fail to load, first verify this exact dependency path:

```text
slangp/shaders_slang/
```

Do not leave the folder named `slang-shaders-master`.

## Final checklist

```text
cHiDeScaler-Neo/
├─ cHiDeScaler-Neo.exe
└─ slangp/
   ├─ shaders_slang/      ← Libretro slang-shaders
   └─ retro crisis/       ← Retro Crisis GDV-NTSC
```
