# Filters and Presets

[English](Home) | [日本語](ja-Filters-and-Presets)

## Filter types: ONNX and GLSL

Neo's built-in filters come in two kinds. Both can be stacked freely and reordered.

| Type | What it is | Main uses | Load |
|---|---|---|---|
| **ONNX** | A common format for running AI models on many systems | AI upscaling, denoising, restoration, temporal stabilization, frame interpolation | Heavier |
| **GLSL** | Programs (shaders) that process video on the GPU | Anime4K, FSRCNNX, sharpening, deinterlacing, CRT, pixel-art scaling, film grain | Mostly lighter |

The filters live in the settings folder (the folder containing `cHiDeScaler-Neo.exe`).

![shaders and models folders](images/folders-shaders-models.png)

- **ONNX** … the `models` folder: AI upscalers such as AnimeJaNai, and improved frame interpolation models in `RIFE`
- **GLSL** … the `shaders` folder: many more filters than the presets use

Each filter is described on these pages:

- [Built-in ONNX Filters](Built-in-ONNX-Filters) — AnimeJaNai, cHiDeNoise, S-VideoNeo, ToHeart 35mm, LosOdy X360, umzi mahou, TemporalFix, NeoRIFE, DRBA
- [Built-in GLSL Filters](Built-in-GLSL-Filters) — Anime4K, FSRCNNX, RAVU, denoise, deband, 7 sharpeners, resize, deint_swa, CRT, Pixel-Perfect, film grain

To add your own filters, see [Adding Custom Filters](Adding-Custom-Filters).

---

## Filter chain

Neo runs the filters in the chain **from top to bottom**. The same filters in a different order give a different picture.

Example: Anime4K Restore (cleans up lines) and Anime4K Upscale (2x).

| Preset | Order | Suits |
|---|---|---|
| Anime4K **R+U** | Restore → Upscale | Low-resolution sources such as 480p: clean the lines, then enlarge |
| Anime4K **U+R** [720p] | Upscale → Restore | 720p HD material: enlarge, then clean the lines |

On one 480p source U+R may look better; on another it can look soft. Results depend heavily on source quality, resolution and the filter setup, so compare while watching. Turning filters on/off and reordering them take effect live while scaling.

---

## Standard presets

Presets ending in **FG** (shown in orange) include frame interpolation. A recommended capture size, if any, is written in `[ ]` in the preset name.

### Anime (HD)

| Preset | Chain | Notes |
|---|---|---|
| **Anime4K Restore S / L** | Anime4K Restore | Anime-focused, no upscaling (1x). Tightens line art. **Works best when captured at 1920x1080.** S is the lightest and runs 1080/24p even on an iGPU; L is about 4x the load of S |
| **Anime4K R+U S / M / L / VL** | Restore → Upscale x2 | Clean up lines, then 2x. Quality goes S → M → L → VL |
| **Anime4K U+R S / M / L / VL [720p]** | Upscale x2 → Restore | 2x, then clean up lines. For 720p HD material |
| **Anime4K NSC L [1080p]** | FSRCNNX denoise → Restore → Upscale | For noisy HD anime: removes noise around edges and sharpens line art. Capture at 1080p, or apply to the source in fullscreen on an FHD monitor |
| **umzi mahou [HD Anime]** | umzi mahou (ONNX) | Light AI upscaler for HD anime: removes mild compression noise with a sharp result. 720p capture often looks better than 1080p |
| **AnimeJaNai HD V3.1 / Sharp** | AnimeJaNai HD (ONNX) | Brings clean HD anime to 4K quality. Faithful to the source; fine background textures survive. Use Sharp for a crisper look |

### Anime (SD, around 480p)

All are aimed at digitally produced anime from the 2000s on.

| Preset | Chain | Notes |
|---|---|---|
| **AniSD+ [SD Anime]** | AniSD → aWarpSharp3 → FSRCNNX | Gives a softer picture on good sources. With some sources it tends to look dull and blurry |
| **W2xEX [SD Anime]** | W2xEX → FSRCNNX | Makes line art darker, thicker and crisper. Suits shows with little detail |
| **SD Anime V2NR** | AnimeJaNai V2 → denoise → Anime4K → Thin HQ | Based on the older AnimeJaNai V2. Sharp and crisp, but can look oily |
| **SD-HD Anime ∞** | AnimeJaNai HD Sharp → Anime4K Restore VL → Upscale L → aWarpSharp3 | For both SD and HD material; avoids a flat look and adds crispness |
| **SD Anime Σ** | AnimeJaNai SD → FSRCNNX → Anime4K Thin HQ | The author's top pick. SD sources look like natural 4K. Thin HQ (thins line art) can be turned off to taste |

### Cel / film-era anime

| Preset | Chain | Notes |
|---|---|---|
| **SD Anime Ω [Cel]** | ToHeart 35mm → FSRCNNX | Brings old anime and LaserDiscs to 35 mm film quality. Originally made for the anime "To Heart" |
| **SD Anime Ω + temporalfix [Cel]** | TemporalFix → ToHeart 35mm → FSRCNNX | Adds temporal stabilization to calm the shimmer AI upscaling causes on shaky old sources |

> Using the digital-anime preset "SD Anime Σ" on cel anime makes things worse: it never learned the old noise, so it emphasizes false contours. Every filter has its strengths and weaknesses.

### Games and pixel art

| Preset | Chain | Notes |
|---|---|---|
| **LosOdy360 [720p] @X360/PS3** | LosOdy X360 → FSRCNNX | 2x for HD games of the Xbox 360 / PS3 era. Reduces that era's jaggies and shimmering artifacts |
| **Pixel-Perfect [Pixel Art]** | PixelPerfect | Integer scaling for pixel art and retro games: each pixel stays a sharp square, and leftover space is filled with black. Set the capture size to **the same resolution as the source** (with Auto, show the source at 1:1) |

### Live action

All work best on 1080p sources.

| Preset | Chain | Notes |
|---|---|---|
| **Live Action [1080p] @FHD** | aWarpSharp3 → FSRCNNX → GEGL Unsharp Mask | No grain, for FHD monitors. Crisp, tight edges |
| **Film [1080p] @FHD** | FSRCNNX → adaptive sharpen → aWarpSharp3 → film grain | For movies. Film grain avoids a flat look and adds film texture |
| **Film [1080p] @4K** | FSRCNNX → GEGL → aWarpSharp3 → adaptive sharpen → film grain | For 4K monitors. Finishes at 4K pixels for the finest result |

### Frame interpolation (FG)

| Preset | Contents |
|---|---|
| **NeoRIFE / S / XS / 1.0 FG** | Interpolation only. Standard if your GPU has headroom, S or XS if it is heavy, 1.0 for the most stable subtitles |
| **NeoRIFE … + FSRCNNX FG** | Interpolation + 2x with FSRCNNX |
| **NeoRIFE … + Anime4K [720p] / [1080p] FG** | Interpolation + Anime4K. Pick the one that matches your capture size |

For the differences between the NeoRIFE models, see [Frame Interpolation](Frame-Interpolation).

---

## Making and editing presets

You can register setups that the standard presets do not have.

1. Click **New**, then **+ Add Filter**, find the filter you want and click it (for example Anime4K Restore M).
2. Add more filters if needed and arrange them with ∧ ∨.
3. Click **Save**. The preset is added at the bottom of the list.
4. Reorder presets by holding and dragging. Preset names can be changed later.

To tweak an existing preset, copy it with **Save As** first. Presets are stored in `presets.json`.

> Besides the filter chain, a preset can store the capture size, aspect correction and crop.

---

## Preset-name colors and glow

Wrapping a preset name in symbols changes its color and glow in the preset list. This is display-only; it does not change any processing.

| Preset name | Shown as |
|---|---|
| `*Preset Name*` | **Glowing gold** |
| `**Preset Name**` | **Glowing cyan** |
| `***Preset Name***` | **Glowing red** |
| `Preset Name FG` | **Orange**, because it ends with `FG` |

Examples:

```text
*Anime Quality*
**Recommended**
***Heavy / High-End***
Film FG
```

Use it to mark favorites or heavy presets.

---

## Order and file locations

- Neo **keeps the chain order you set**. Built-in filters such as CRT Beam Simulator-Neo are processed where you put them.
- If a preset refers to a model, shader or external `.slangp` pack that is missing, put the file back where it was.
