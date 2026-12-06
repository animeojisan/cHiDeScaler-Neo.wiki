# ONNX Backends and Optional Packs

[English](Home) | [日本語](ja-ONNX-Backends)

A **backend** is the part that runs ONNX filters (AI upscaling and frame interpolation). Besides the standard **DirectML**, Neo offers three backends built specifically for each GPU vendor.

![NeoRTX / NeoAMD / NeoARC](images/backends-cards.png)

---

## DirectML vs dedicated backends

| | DirectML (standard) | NeoRTX / NeoAMD / NeoARC (optional packs) |
|---|---|---|
| GPUs | Works on any GPU; built into Windows | Each made for its own GPU family |
| Setup | Included. Works out of the box | Download the pack from Releases and copy it in |
| Speed | Baseline | Several times faster on supported models |
| Unsupported models | — | **Fall back to DirectML automatically**, so they still work |

If you are new to Neo, try the presets with the main app alone (DirectML) first. If it feels heavy, add the pack for your GPU.

---

## Which one should I install?

| Your GPU | Recommended | Speed vs DirectML (approx.)¹ |
|---|---|---|
| **GeForce RTX 30 / 40 / 50** | **NeoRTX** | about 3x |
| **Radeon RX 9000 (RDNA 4)** | **NeoAMD** | about 1.5–2x |
| **Intel Arc A / B** | **NeoARC** | about 5x² |
| GeForce RTX 20 | DirectML, or TensorRT | TensorRT: about 1.6–2.3x depending on the model |
| Other GPUs / iGPUs | DirectML | — |

¹ Summary values from the main README. The gain depends on the model, input resolution and interpolation factor. This is not a ranking of the three vendors under identical conditions.

² Intel Arc does not get along well with DirectML and is very slow there to begin with. NeoARC recovers the speed it could not reach before, so the factor is large. **It does not mean Arc is faster than RTX.**

---

## Installing (NeoRTX / NeoAMD / NeoARC)

1. Open [Releases](https://github.com/animeojisan/cHiDeScaler-Neo/releases) and download the `...-Backend-Pack.zip` for your GPU from **Assets**.
2. Right-click the ZIP → "Extract All".
3. Open the extracted folder and **select and copy everything inside it**.
4. Paste it into the matching folder inside Neo's `backends` folder.

| Pack | Paste into | What should be directly inside when correct |
|---|---|---|
| NeoRTX-Backend-Pack | `backends\neortx\` | `backend.json`, `neo_rtx_backend.dll`, `models` folder |
| NeoAMD-Backend-Pack | `backends\neoamd\` | `backend.json`, `neo_amd_backend.dll`, `models` folder |
| NeoArc-Backend-Pack | `backends\neoarc\` | `runtime` folder (containing `openvino_c.dll`) |

> **Copying the folder itself will not be detected.** Put the contents in directly so you do not end up one level too deep, like `backends\neortx\NeoRTX-Backend-Pack\...`.

5. Restart Neo and, in the Full layout, **check** **NeoRTX** (or NeoAMD / NeoARC). Processing switches to the dedicated backend immediately.

### Checking the effect

Turn on **Stats** and compare the ONNX filter times. An example from the author's PC (with an RTX GPU):

| Filter | DirectML | NeoRTX |
|---|---:|---:|
| TemporalFix | 12.9 ms | **3.3 ms** |
| ToHeart 35mm | 16.4 ms | **3.3 ms** |
| Total | 29 ms, delay 1 frame | **11 ms, delay 0 frames** |

About 4–5x per filter. The time saved lets you try heavier filters and higher interpolation factors.

---

## NeoRTX (GeForce RTX 30 / 40 / 50)

- Dedicated processing built for NVIDIA CUDA `sm_80`, `sm_86`, `sm_89` and `sm_120`. On GeForce this means the RTX 30, 40 and 50 series.
- Supported RIFE (NeoRIFE), DRBA, TemporalFix and the main upscaling models have dedicated paths. Other ONNX models run on the main app's DirectML.
- Supports high-factor Boost and scene-change detection.
- The first choice for speed on RTX 30 / 40 / 50. Faster than TensorRT on supported models.

**Measured (RTX 5070 Ti, NeoRIFE v1.6, 1920×1080):** time per frame pair at x5 / x15 — XS **3.230 / 4.320 ms**, S **4.665 / 5.830 ms**, standard **6.455 / 7.915 ms** (median of 4 runs).

## NeoAMD (Radeon RX 9000 / RDNA 4)

- Dedicated processing for AMD RDNA 4 `gfx1200` and `gfx1201`. Measured on an RX 9060 XT (`gfx1200`).
- Needs a HIP environment usable on the selected GPU. The pack tries ROCm 10 first, then ROCm 7.2 automatically. If neither works, Neo stays on DirectML.
- **NeoAMD** appears in the GUI only when a compatible pack and a supported GPU are found.

**Measured (RX 9060 XT, NeoRIFE v1.6, 1280×720):** XS **4.26 ms** (DirectML 15.78 ms), S **5.52 ms** (19.22 ms), standard **6.69 ms** (28.13 ms).

## NeoARC (Intel Arc A / B)

- Dedicated processing that bundles the OpenVINO runtime for Intel GPUs.
- Works on Intel adapters whose name contains "Arc". With GPU selection on **Auto**, there must be exactly one Arc candidate; if there are several, select the GPU explicitly.
- Unsupported models and failures fall back to DirectML.

**Measured:** NeoRIFE XS at 720p, 24 fps input at x10 — about **13 ms** per pair, **210–225 fps** displayed (target 240 fps).

---

## TensorRT (GeForce RTX 20 / 30 / 40 / 50)

TensorRT is an optional backend for supported NVIDIA GeForce RTX GPUs. It is distributed as a separate pack to keep the main app small.

1. Download and extract `Neo-TensorRT-Backend-Pack-...-Part1-of-2.zip` and `Part2-of-2.zip`.
2. Put the pack contents in `backends\tensorrt\`. Check that `backends\tensorrt\backend.json` exists.
3. Restart Neo and check **TensorRT** in the Full layout.

- TensorRT engines are built on your PC for each combination of GPU, model and resolution. **The first run takes a while.**
- Engines built on a different GPU generation cannot be copied over.
- Models TensorRT cannot run are processed by DirectML.
- While using TensorRT, adjust crop values on DirectML first and then save them to the preset.

**DirectML vs TensorRT (RTX 5070 Ti)**

| Filter | Input | DirectML | TensorRT | Speed-up |
|---|---:|---:|---:|---:|
| AnimeJaNai HD V3.1 Performance | 854×480 | ~3.83 ms | ~2.33 ms | **~1.64x** |
| AnimeJaNai SD V1 beta34 Compact | 640×480 | ~10.58 ms | ~4.70 ms | **~2.25x** |
| RIFE v4.22 Lite | 1280×720 | ~28.21 ms | ~12.36 ms | **~2.28x** |

On RTX 30 / 40 / 50, try NeoRTX first. On RTX 20, compare TensorRT with the same preset if you want more speed.

---

## Filter packs

Separate from backends, there are optional packs that add filters.

### MVUtensils-Neo (temporal denoise)

A temporal denoiser (MDegrain-style) that uses motion vectors to reference neighboring frames and reduce noise.

1. Extract `MVUtensils-Backend-Pack.zip` and place the **`MVUtensils-Neo` folder** inside as `backends\MVUtensils-Neo\`.
2. Once it passes the check, **MVUtensils-Neo** appears in the **+ Add Filter** list. Add, reorder, toggle and save it in presets like any other filter.

- Defaults: radius=4, 16x16 blocks, 8x8 overlap, pel=2, 8-bit. radius ranges from 1 to 25; higher values increase delay, CPU load and memory use.
- No Python install, PATH change or registry change is needed.

### DLSSNR (RTX 50, experimental)

Experimental image processing using NVIDIA DLSS Neural Rendering (DLSS 5). For supported RTX 50 GPUs; applied before frame interpolation.

- Needs a separate pack. NVIDIA's DLSSNR runtime DLLs are not bundled with Neo.
- Check **DLSSNR** in the GUI to use it. The ✎ button adjusts strength and other values, which you can store with **Save**.
- DLSSNR on/off is not stored in regular presets. Enable it manually when you want it.
- Normal DirectML / TensorRT / NeoAMD / GLSL / capture operation does not need any NVIDIA DLSS/NGX files.

---

## Troubleshooting

| Symptom | What to check |
|---|---|
| NeoRTX / NeoAMD / NeoARC does not appear in the GUI | Are the pack contents **directly** inside `backends\neortx\` etc. (not the whole folder)? Is the GPU supported? Did you restart Neo? |
| Checking it does not make things faster | Look at each filter line in **Stats**. Unsupported models run on DirectML |
| NeoAMD cannot be used | Is it RDNA 4 (RX 9000)? Is the GPU driver up to date? |
| NeoARC cannot be selected | Select the Arc GPU explicitly in GPU selection (PCs with several GPUs) |
| TensorRT does not appear or does not work | Does `backends\tensorrt\backend.json` exist? The cause is recorded in `cHiDeScaler-Neo.log` |

See also [Troubleshooting](Troubleshooting).
