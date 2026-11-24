# ONNX backends and optional packs

[English](Home) | [日本語](ja-ONNX-Backends)

The backend runs AI filters and frame interpolation on your GPU. Start with **DirectML**, which comes with Neo. If a preset runs slowly, use the table below to find an optional pack for your GPU.

## Supported GPUs and expected speed

| Backend | Requirements for the public pack | Approximate speedup over DirectML¹ |
|---|---|---|
| **NeoRTX** | NVIDIA CUDA targets `sm_80`, `sm_86`, `sm_89` and `sm_120`. GeForce targets include RTX 30, 40 and 50 series. For RTX 20 series, use DirectML or the TensorRT option below. | 3× |
| **NeoAMD** | AMD RDNA 4 targets `gfx1200` and `gfx1201`. Tested on RX 9060 XT (`gfx1200`); the pack also contains code for `gfx1201`. | 1.5–2× |
| **NeoARC** | Select an Intel adapter whose Windows GPU name contains “Arc”. Automatic selection requires a single Arc candidate. Select the adapter explicitly if several are present. | 5× |

¹ These are the project’s [README figures](https://github.com/animeojisan/cHiDeScaler-Neo#readme). Workloads differ across vendors. The model, input resolution, multiplier and choice of execution path all affect the result.

## Installing the pack and checking model support

Extract the **contents of the runtime pack** into the directory below, relative to the Neo executable, then restart Neo.

| Directory | Files to check if the backend is missing in the GUI |
|---|---|
| `backends/neortx/` | `backend.json` and `neo_rtx_backend.dll` directly inside |
| `backends/neoamd/` | `backend.json` and `neo_amd_backend.dll` directly inside |
| `backends/neoarc/` | `runtime/openvino_c.dll` inside the directory. Neo checks this file and the selected GPU for NeoARC. |

NeoRTX uses CUDA kernels and NeoAMD uses RDNA 4 kernels for supported RIFE, DRBA and TemporalFix models. Both reuse the host DirectML runtime for general ONNX execution. NeoAMD requires a working HIP environment for the selected GPU. The pack probes ROCm 10 first and then tries 7.2 if necessary. NeoARC includes the OpenVINO runtime for Intel GPU inference.

## Measured examples

- **NeoRTX / RTX 5070 Ti** — NeoRIFE v1.6 at 1920×1080, using 48 consecutive synthetic input pairs. At x5 and x15 respectively, XS took **3.230 and 4.320 ms**, S **4.665 and 5.830 ms**, and standard **6.455 and 7.915 ms**. These are backend times per pair, aggregated from four trial medians.
- **NeoAMD / RX 9060 XT** — In the NeoRIFE v1.6 benchmark at 1280×720, the input pair changed each time. Median times were **4.26 ms** for XS (DirectML 15.78 ms), **5.52 ms** for S (19.22 ms) and **6.69 ms** for standard (28.13 ms).
- **NeoARC** — A playback test using Lite50 at 720p, 24 fps input and x10 recorded about **13 ms** of computation per pair and **210–225 fps** presented against a 240 fps target. The record does not identify a GPU SKU, so it cannot predict performance across Arc devices.

To compare backends on your PC, keep the GPU, clip, preset and multiplier fixed and switch between DirectML and the dedicated backend. Capture and VSync waits can also affect the presentation rate shown in Stats.

## DirectML

DirectML is the standard ONNX backend in the normal Neo package. It is intended to provide broad Windows GPU compatibility.

For most users, start with DirectML.

## TensorRT

TensorRT is an optional backend for supported NVIDIA GeForce RTX GPUs.

Current Neo backend design targets:

- RTX 20 Series
- RTX 30 Series
- RTX 40 Series
- RTX 50 Series

The TensorRT backend is distributed separately so that the normal Neo package can remain small and simple.

## Installing the TensorRT backend pack

Extract the TensorRT pack. Copy its contents into `backends/tensorrt/` under the folder containing `cHiDeScaler-Neo.exe`. After copying, check that `backends/tensorrt/backend.json` exists.

## Engine generation

TensorRT engines are generated on the user's PC for a specific combination of GPU, model, resolution, and profile. The first run can therefore take longer.

Do not assume an engine generated for one GPU can be copied to a different GPU generation.

## Fallback

Models that cannot use the TensorRT path may use DirectML instead, depending on the current Neo build and model compatibility.

## Choosing a backend for GeForce RTX

Use **DirectML** when compatibility and simplicity are most important.

**For speed on GeForce RTX 30, 40 and 50 series, start with NeoRTX.** Its dedicated processing paths can run supported models faster than TensorRT. On RTX 20 series, start with DirectML and compare TensorRT on the same preset if you need more speed.

## DirectML and TensorRT benchmark (RTX 5070 Ti)

| Filter                          |    Input |  DirectML |  TensorRT |    Speedup |
| ------------------------------- | -------: | --------: | --------: | ---------: |
| AnimeJaNai HD V3.1 Performance  |  854×480 |  ~3.83 ms |  ~2.33 ms | **~1.64×** |
| AnimeJaNai SD V1 beta34 Compact |  640×480 | ~10.58 ms |  ~4.70 ms | **~2.25×** |
| RIFE v4.22 Lite                 | 1280×720 | ~28.21 ms | ~12.36 ms | **~2.28×** |
