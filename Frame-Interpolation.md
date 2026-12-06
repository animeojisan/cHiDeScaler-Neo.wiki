# Frame Interpolation

[English](Home) | [日本語](ja-Frame-Interpolation)

Frame interpolation creates new in-between frames between the original ones to make motion smoother. Neo supports NeoRIFE and DRBA, with factors of **x2, x2.5 and x3 to x15**.

---

## How to use it

1. Pick a preset ending in **FG** (for example `NeoRIFE FG`), or add an interpolation model to the filter chain.
2. Choose the factor under **Frame interpolation** in the GUI.
3. At high factors (x2.5 and above), turn on **Boost** for a large speed-up.
4. Use it with **VSync off**. Turning off vertical sync in your GPU driver is also recommended.

Even on a 60 Hz monitor, x5 for 120 fps or x10 for 240 fps gives a noticeably smoother viewing experience.

---

## The four NeoRIFE models

NeoRIFE is an improved RIFE for anime and live action. It is designed to keep subtitles and UI steady while making motion smoother; even lyrics scrolling in the background hold their shape better.

| Model | Notes | File |
|---|---|---|
| **NeoRIFE (standard)** | The best quality. For GPUs with headroom | `models/RIFE/NeoRIFE_v1_6_fp16.onnx` |
| **NeoRIFE S** | Computes motion at 75% resolution for a lighter load. Looks almost the same as standard | `models/RIFE/NeoRIFE_v1_6_Lite75_fp16.onnx` |
| **NeoRIFE XS** | Computes at 50% resolution: the lightest. Thin text may wobble a little, but quality is good for the load | `models/RIFE/NeoRIFE_v1_6_Lite50_fp16.onnx` |
| **NeoRIFE 1.0** | The older version, with stronger training on limited animation. Less smooth, but subtitles are especially stable and motion looks natural | `models/RIFE/NeoRIFE_fp16.onnx` |

**Which one?** Standard if your GPU has headroom, S or XS if it is heavy, 1.0 if stable subtitles matter most.

### Anime and live action

- **Anime:** smooths backgrounds scrolling sideways while keeping subtitles and UI on top of them from flickering.
- **Live action:** camera pans that follow a person, or a car crossing the screen, look smoother. Where something hidden is revealed — a hand passing in front of a face, say — edges can warp.

---

## DRBA

**distilDRBA v2 Lite** is anime-oriented interpolation that tries not to break the "holds" of Japanese anime drawn on twos and threes. Making every motion as smooth as possible is not its goal.

| | Suited to |
|---|---|
| **NeoRIFE** | Video in general, when you want continuous smooth motion |
| **DRBA** | Anime, when you want to keep some of the drawn-on-twos character and holds |

Neither is "better"; they aim at different things.

---

## Boost

**Boost** makes high-factor interpolation with supported RIFE-type models (NeoRIFE and others) much faster.

- Effective at **x2.5 and above**. The higher the factor, the bigger the difference.
- Available with DirectML, NeoRTX, NeoAMD and NeoARC (not TensorRT).
- The output changes very slightly. Some scenes measure a difference of a few hundredths of a percent, which is practically invisible.

### Measured example (author's PC, 1080/24p source, NeoRTX, NeoRIFE standard)

| Setting | Result |
|---|---|
| x2.5 (60 fps) | Around 25% GPU load, plenty of headroom |
| x15 (360 fps), Boost off | GPU load over 95%, tops out around 230 fps. Generating 14 in-between frames every time is too much |
| x15 (360 fps), **Boost on** | **Reaches 360 fps**, GPU load drops to around 30% |

An RX 9060 XT (NeoAMD) also reaches 360 fps on 1080/24p. When comparing, use the same video and factor with **Stats** on.

With NeoRTX's supported Lite models, when Boost detects a cut (scene change), it shows the previous frame for the first half of the interval and the next frame for the second half, so two different scenes are not blended together.

---

## Output frame rate

The target fps after interpolation is **the input fps actually accepted × the factor**.

| Input | Factor | Target output |
|---|---|---|
| 24 fps | x2.5 | 60 fps |
| 24 fps | x5 | 120 fps |
| 24 fps | x15 | 360 fps |
| 60 fps | x2 | 120 fps |

- At x15, up to 14 frames are generated between each pair of originals.
- **Present** fps in the stats and your monitor's Hz are different values. **With VSync on, presentation waits for the screen refresh**, so you cannot exceed the monitor's Hz.
- **FPS cap** tends to break the relationship between neighboring frames and causes unnatural stutter. Unless you have a specific reason, keep **FPS cap off** and use a higher interpolation factor instead for natural smoothness.

---

## If it is heavy or stutters

- Lower the factor until the fps in the stats is stable
- Turn on Boost (x2.5 and above)
- Switch to a lighter model (S or XS)
- Lower the capture size
- Remove other ONNX filters
- Hide the GUI and the control panel while watching (more stable)
- Fullscreen tends to be smoother than windowed
- Use the dedicated backend for your GPU ([NeoRTX / NeoAMD / NeoARC](ONNX-Backends))

Subtitles, UI, occlusion and hard cuts make interpolation errors easier to see with any model. See [Known Limitations](Known-Limitations).
