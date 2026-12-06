# Troubleshooting

[English](Home) | [日本語](ja-Troubleshooting)

When reporting a problem, turn on **Save log** in the GUI, reproduce the issue, and attach `cHiDeScaler-Neo.log`. The log may contain window titles and file paths, so check it before posting it publicly.

---

## Startup and display

### Neo does not start
Re-extract the complete package to a different folder. Check that security software has not quarantined anything, and look for errors in `cHiDeScaler-Neo.log`. Moving only the EXE somewhere else does not work.

### The picture is black
- For paid streaming services, turn off hardware acceleration in your browser ([FAQ](FAQ#paid-streaming-video-is-black)).
- Minimized windows cannot be captured. Keep the source window visible while scaling.

### Windows running as administrator cannot be controlled
To scale and control a window running as administrator (some games), Neo must also run as administrator. Use **Restart as admin** in the Full layout, then select the target window again after the restart.

### "Scaling stopped because another window covered the source."
If another window covers the source window while scaling, Neo stops scaling for safety. Move the covering window away and scale again.

### "The source window cannot keep the requested capture resolution."
Shown when the source window cannot be resized to the requested size. Set the capture size to **Auto**, or choose a size the window supports.

### Capture size has no effect in fullscreen
While the source is fullscreen, the capture size setting is temporarily disabled and the captured source's resolution is used. When you return the source to windowed mode, the selected capture size is reapplied automatically.

---

## Speed and smoothness

### Very low fps or stutter
1. Turn on **Stats** and check each filter's processing time ([Reading the stats](Interface-and-Controls#reading-the-stats)).
2. Try, in this order: lower the capture size, remove heavy filters, lower the interpolation factor.
3. For frame interpolation, turn **VSync and FPS cap off**, and at x2.5 and above turn **Boost on**.
4. Install the dedicated backend for your GPU (NeoRTX / NeoAMD / NeoARC).

See [Performance Tips](Performance-Tips) for more.

### The source video stutters even before scaling (YouTube etc.)
If the video drops frames even when Neo is not scaling, the browser's own drawing is the cause. Neo can only process the frames it receives, so a stuttering source still stutters after scaling.

- On YouTube, open **⚙ (Settings)** in the player and turn **Ambient mode** **off**. It is especially heavy on 4K setups. See the [FAQ](FAQ#youtube-video-stutters-even-before-scaling).

### "The filter is overloaded." / "Insufficient performance. Scaling will stop."
The filters are too heavy and processing cannot keep up. Switch to a lighter filter or lower the capture size. To disable only the automatic stop, turn **Load Detection** off (playback continues, but it stays heavy).

---

## Backends

### NeoRTX / NeoAMD / NeoARC does not appear
- Check that the **contents** of the pack are directly inside `backends\neortx\` etc. Copying the whole folder puts it one level too deep and it is not detected.
- Check that your GPU is supported (NeoRTX: RTX 30/40/50, NeoAMD: RX 9000, NeoARC: Intel Arc).
- Restart Neo after copying the files.

See [ONNX Backends and Optional Packs](ONNX-Backends#troubleshooting).

---

## Filters

### CRT Beam Simulator-Neo is missing
CRT Beam Simulator-Neo is a **built-in filter**, not an external add-on. Re-extract the complete package and check which release you are using.

### Retro Crisis appears but fails to load
See [Installing Retro Crisis GDV-NTSC](Retro-Crisis-GDV-NTSC). In particular, check this layout and that `slang-shaders-master` was renamed to `shaders_slang`:

```text
slangp/shaders_slang/
slangp/retro crisis/
```

### A preset is broken after updating
Check that the models, shaders and external data the preset refers to are present in the new folder. Files you added yourself must also be copied to the new folder.
