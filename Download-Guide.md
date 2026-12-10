# Download Guide

[English](Home) | [日本語](ja-Download-Guide)

> **Neo works with the main app (`cHiDeScaler-Neo-vX.Y.Z.zip`) alone.**
> On any GPU, just download and extract the main app to use AI upscaling, denoising, frame interpolation and the other main features (DirectML).

The **Assets** list on [Releases](https://github.com/animeojisan/cHiDeScaler-Neo/releases) has many ZIP files, but everything other than the main app is **optional**. A pack is only for when you want more speed: add the one that matches your GPU later. Try the main app on its own first.

---

## 1. Check your GPU

Open Task Manager (`Ctrl`+`Shift`+`Esc`) → **Performance** → **GPU**. The GPU name is shown at the top right.

---

## 2. Optional speed-up pack for your GPU

| Your GPU | Required | For more speed (optional) | Copy to |
|---|---|---|---|
| **GeForce RTX 30 / 40 / 50** | Main app | `NeoRTX-Backend-Pack.zip` | `backends\neortx\` |
| **Radeon RX 9000** (RX 9060 / 9070 etc., RDNA 4) | Main app | `NeoAMD-Backend-Pack.zip` | `backends\neoamd\` |
| **Intel Arc A / B** (A750 / A770 / B570 / B580 etc.) | Main app | `NeoArc-Backend-Pack.zip` | `backends\neoarc\` |
| **GeForce RTX 20** | Main app | TensorRT (both Part1 and Part2) | `backends\tensorrt\` |
| GeForce GTX, Radeon RX 7000 or older, integrated GPUs, etc. | Main app | None (runs on DirectML) | — |

- **Main app** = `cHiDeScaler-Neo-vX.Y.Z.zip`. It works on any GPU by itself (DirectML).
- `X.Y.Z` is the version number. Pick the one at the top of Releases (the latest).
- Models a dedicated pack does not support fall back to DirectML automatically, so installing a pack never breaks anything.
- On RTX 30 / 40 / 50, NeoRTX is faster than TensorRT. You do not need both.

---

## 3. Optional packs

Add these only if you want them. They can be combined with the GPU pack above.

| Pack | What it adds | For | Copy to |
|---|---|---|---|
| `MVUtensils-Backend-Pack.zip` | Temporal denoising filter (MVUtensils-Neo) | Any PC | `backends\MVUtensils-Neo\` (the whole folder) |
| `nvngx_dlssnr.zip` | DLSSNR (DLSS 5), experimental | GeForce RTX 50 | `backends\dlssnr\runtime\` (the DLL only) |
| TensorRT (Part1 and Part2) | TensorRT backend | GeForce RTX 20 / 30 / 40 / 50 | `backends\tensorrt\` |

---

## 4. Approximate file sizes

Sizes vary slightly between versions.

| File | Size |
|---|---:|
| Main app `cHiDeScaler-Neo-vX.Y.Z.zip` | about 80 MB |
| `NeoRTX-Backend-Pack.zip` | about 250 MB |
| `NeoAMD-Backend-Pack.zip` | about 225 MB |
| `NeoArc-Backend-Pack.zip` | about 80 MB |
| TensorRT Part1 + Part2 | about 3.3 GB (both together) |
| `nvngx_dlssnr.zip` | about 110 MB |
| `MVUtensils-Backend-Pack.zip` | about 10 MB |
| `cHiDeScaler-Neo-vX.Y.Z-source.zip` | Source code (not needed to use the app) |

---

## 5. Tips for copying

- For **NeoRTX / NeoAMD / NeoARC / TensorRT**, copy the **contents** of the extracted folder into the destination. If you copy the folder itself, it ends up one level too deep and is not detected.
- Only for **MVUtensils**, copy the `MVUtensils-Neo` folder itself into `backends`.
- After copying, restart Neo and tick the backend (NeoRTX etc.) in the Full view.

For how to confirm a pack is installed correctly and more details, see [ONNX Backends and Optional Packs](ONNX-Backends). If something does not work, see [Troubleshooting](Troubleshooting).
