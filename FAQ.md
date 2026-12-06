# FAQ

[English](Home) | [日本語](ja-FAQ)

## Basics

### Is it free? Does it need installing?
It is free. There is nothing to install: extract the ZIP and run `cHiDeScaler-Neo.exe`. You can put the folder anywhere. See [Getting Started](Getting-Started).

### What windows can it be used with?
Any window Windows Graphics Capture can capture: media players, browsers, games, visual novels, capture software and so on. While scaling, you can keep using the source window with the mouse.

### Does it work on integrated graphics (iGPU)?
Yes. For example, on the iGPU of a Core i3-9100, a 1080/24p capture runs `Anime4K Restore S` alone without dropped frames. A stronger iGPU can also run `Anime4K Restore L` at 1080/24p.

### Does Neo require an NVIDIA GPU?
No. The standard DirectML works on any GPU. Packs for your GPU make it faster: **NeoRTX** for GeForce RTX 30/40/50, **NeoAMD** for Radeon RX 9000, **NeoARC** for Intel Arc. See [ONNX Backends and Optional Packs](ONNX-Backends).

### Is HDR supported?
Neo is designed to process and output SDR video. HDR video is converted to SDR with **HDR highlight protection**.

### Is Neo portable?
Yes. Keep the package folder structure intact. Settings are stored in `settings.json` and presets in `presets.json`.

---

## Video and streaming

### Paid streaming video is black
Paid streaming services protect their video and display it directly from the GPU, so scaling it as is can show a black picture. Turning off **hardware acceleration** in your browser lets Neo capture the video.

| Browser | Where to find it |
|---|---|
| **Chrome** | Settings → "System" → turn off "Use graphics acceleration when available" → "Relaunch" |
| **Edge** | Settings → "System and performance" → "System" → turn off "Use graphics acceleration when available" → "Restart" |
| **Firefox** | Settings → "General" → "Performance" |

Then play the stream and scale it with Neo as usual.

### Streamed anime shows combing (stripes)
The video was made progressive without deinterlacing. Put **deint_swa** before the AI upscaler to blend the stripes away. See [Built-in GLSL Filters](Built-in-GLSL-Filters#deinterlacing).

### YouTube video stutters even before scaling
YouTube's **Ambient mode** (shown as 「シネマティック ライティング」 in Japanese; it lights up the area around the player in the video's colors) can be the cause. The glow is redrawn throughout playback, so on a 4K monitor in particular it makes the browser's own drawing heavy and the video drops frames before Neo even captures it.

Click **⚙ (Settings)** at the bottom right of the player → **Ambient mode** → **Off**.

### Which preset should I use?
Choose by source type and resolution. Good starting points: Anime4K Restore / AnimeJaNai HD for HD anime, SD Anime Σ for SD anime, SD Anime Ω for old cel anime and LaserDiscs, Live Action / Film for live action, Pixel-Perfect for pixel art. See the list in [Filters and Presets](Filters-and-Presets#standard-presets).

### What capture size should I use?
Basically **the source's native resolution**: 1280x720 for a game made at 720p, 1920x1080 for Anime4K Restore. See [Upscaling](Upscaling#capture-size-decides-the-quality).

### On a 4K monitor the effect is weak or heavy
Filtering a 4K fullscreen picture as is means processing 3840x2160, which changes both the effect and the load. Set the capture size to 1920x1080, or resize at the top of the chain. See [Upscaling](Upscaling#careful-with-4k--1440p-monitors).

### It stutters when the source window is small
Scaling a small window can stutter. Put the source in fullscreen before scaling, or set a capture size.

---

## Frame interpolation

### Can I lower the fps to 8 or so and then use x15?
Turn on **FPS cap** and enter a value, and filters run at that fps. However, combining FPS cap with interpolation tends to break the relationship between neighboring frames and causes stutter. Unless you have a specific reason, keep FPS cap off.

### Should I turn Boost on?
If you use interpolation at x2.5 or above, the benefits outweigh the cost. The quality difference is practically invisible, and the higher the factor, the bigger the speed-up.

### Should I turn VSync on?
For frame interpolation, turn it off. With VSync on, you cannot exceed your monitor's Hz. Turn off vertical sync in your GPU driver too.

---

## Adding filters

### Can I add my own ONNX / GLSL filters?
Yes. Put ONNX models in the `models` folder and mpv-compatible GLSL in the `shaders` folder. Subfolders work, and no restart is needed. See [Adding Custom Filters](Adding-Custom-Filters).

### Can Neo load external Libretro `.slangp` presets?
Yes. Neo scans external presets placed under `slangp/`. Retro Crisis GDV-NTSC is one example. See [Installing Retro Crisis GDV-NTSC](Retro-Crisis-GDV-NTSC).

### Is CRT Beam Simulator-Neo bundled with Neo?
Yes. **It is a built-in Neo filter.** No separate download is needed.

### Does CRT Beam Simulator-Neo replace CRT Geom or mask shaders?
No. Beam simulation is a different temporal effect and can be combined with spatial CRT appearance shaders.
