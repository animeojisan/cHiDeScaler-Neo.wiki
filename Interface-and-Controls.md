# Interface and Controls

[English](Home) | [日本語](ja-Interface-and-Controls)

This page explains every item in Neo's GUI, plus the control panel, stats and shortcuts shown while scaling. Hover over an item in the GUI to see a short tooltip as well.

---

## GUI layouts: Mini / Basic / Full

Use **Mini / Basic / Full** at the top right to switch between three GUI sizes. Only the visible items change; all settings are shared.

| Layout | Contents |
|---|---|
| **Mini** | Just the Scale button, the preset and the capture size. For everyday use |
| **Basic** | The common items (display mode, capture size, stats, frame interpolation, Boost, duplicate reduction, …) and the stats readout |
| **Full** | Everything: filter chain editing, backends, GPU selection, shortcuts and more |

**Mini**

![Mini](images/gui-mini-en.png)

**Basic**

![Basic](images/gui-basic-en.png)

**Language** at the top right switches the GUI language. Nine languages are included; **Auto** picks your Windows display language. To add a language, see [Custom Languages](Custom-Languages).

---

## All items in the Full layout

![Full layout items](images/gui-full-en-annotated.png)

### Top: scaling and presets

| No. | Item | Description |
|---:|---|---|
| 1 | **Scale** | Starts scaling with the filters applied. While running it shows the running state; press again to stop. Default shortcut **Ctrl+Alt+Z** |
| 2 | **Preset** | Picks a saved filter setup. Switching while scaling takes effect immediately. For colored preset names, see [Filters and Presets](Filters-and-Presets#preset-name-colors-and-glow) |
| 3 | **Save / Save As / New / Delete** | Saves the current filter chain and settings to a preset. **Save As** is handy for copying an existing preset into a new one |
| 4 | **Mini / Basic / Full** | Switches the GUI layout |
| 5 | **Language** | Switches the GUI language (Auto / each language) |
| 6 | **Target** | The window to scale. After starting Neo, click the window you want to scale |

### Filter chain

| No. | Item | Description |
|---:|---|---|
| 7 | **Filter Chain / + Add Filter** | The filters used by the current preset, applied **from top to bottom**. **+ Add Filter** adds built-in or user-added GLSL / ONNX filters. You can also reorder by holding and dragging the left edge of a row |
| 8 | **∧ ∨ 🗑** | Move a filter up / down, or remove it. The checkbox on the left turns each filter on or off, live while scaling. Filters with adjustable parameters (Resize, CRT, …) show an **Edit** button |

### Display and capture

| No. | Item | Description |
|---:|---|---|
| 9 | **Display: Fullscreen / Windowed** | **Fullscreen** scales to the whole monitor. **Windowed** scales into a window 1.0 to 6.0 times the size of the source window (type the value or pick it from ▼). Handy for watching in high quality while doing something else |
| 10 | **Resize** | The final resize method that fits the chain output to the screen or window (used for both enlarging and shrinking). The default **spline36** is fine in most cases. Choose nearest-neighbor to keep pixel art crisp |
| 11 | **Capture size** | **The resolution Neo captures at before filtering.** The most important setting in Neo. **Auto** captures the target at its current size. A fixed size resizes the source window's client area to that size before capturing. You can also type a value. See [Upscaling](Upscaling#capture-size-decides-the-quality) |
| 12 | **Aspect correction** | Fixes a wrong aspect ratio (for example 720x480 4:3 video without an aspect flag looks stretched sideways). Manual sets width/height scales; 4:3 (Auto) / 16:9 (Auto) calculate them. Only the final display is corrected; processing resolution does not change |
| 13 | **Crop** | Cuts pixels off the left, top, right and bottom of the captured image before filtering. Use it to remove a player's control bar and keep only the video. You can also drag a rectangle with the mouse. See [Aspect Ratio and Crop](Aspect-Ratio-and-Crop) |

> Capture size, aspect correction and crop can be saved in presets.

### Processing and backends

| No. | Item | Description |
|---:|---|---|
| 14 | **FPS cap** | Limits the fps passed to filters and interpolation to reduce load, useful for heavy filters on 60 fps sources. It tends to make interpolated motion uneven, so leave it off unless you have a specific reason |
|  | **Duplicate reduction** | Detects repeated frames precisely (such as anime drawn on twos and threes) and skips the heavy processing. The more still the scene, the lower the load. Good for saving power |
|  | **Smooth pacing** | Evens out presentation timing to reduce stutter in scrolling and video. Recommended on |
|  | **VSync** | Syncs to the monitor refresh to prevent tearing. With VSync on, fps cannot exceed the monitor's refresh rate, so **turn it off for high-factor frame interpolation** (also turn off vertical sync in your GPU driver) |
|  | **NeoRTX / NeoAMD / NeoARC / TensorRT** | Selects the backend that runs ONNX filters. Shown only when the matching pack and GPU are present. Unchecked means the standard DirectML. See [ONNX Backends](ONNX-Backends) |
|  | **DLSSNR ✎** | Experimental image processing for RTX 50 GPUs (DLSS Neural Rendering). Needs a separate pack. ✎ opens its settings |

### Display and behavior options

| No. | Item | Description |
|---:|---|---|
| 15 | **Stats** | Shows processing times and fps at the bottom of the GUI ([reading the stats](#reading-the-stats)) |
|  | **Keep GUI on top** | Keeps Neo's GUI above other windows |
|  | **Show control panel** | Shows the control panel at the top center while scaling. Learn the shortcuts before turning it off |
|  | **Load Detection** | Stops scaling automatically to protect the PC when a critical overload continues. Off disables only the automatic stop; playback keeps running |
|  | **Client area only** | Captures without the source window's title bar. Turned on automatically while a capture size is selected |
|  | **Save log** | Saves detailed diagnostics to `cHiDeScaler-Neo.log` (rotated automatically, 10 MB × 3). Use it when reporting problems |
| 16 | **GPU** | Selects the GPU used for processing. **Auto** is fine in most cases. Entries ending in [Vulkan] run GLSL through Vulkan. See [GPU Selection and Vulkan](GPU-Selection-and-Vulkan). 📁 on the right opens the settings folder |
| 17 | **Auto-hide cursor** | Hides the cursor on the scaled screen after the set number of seconds without movement |
|  | **Natural cursor speed** | Makes the cursor move at normal desktop speed on the scaled screen (off = speed relative to the source window) |
|  | **Restart as admin** | Neo must run as administrator to control windows that run as administrator (some games) |
|  | **Start in notification area** | Starts Neo when you sign in to Windows and keeps the GUI in the notification area |

### Frame interpolation and shortcuts

| No. | Item | Description |
|---:|---|---|
| 18 | **Frame interpolation / Boost** | The output factor for interpolation filters (x2, x2.5, x3 to x15). **Boost** greatly speeds up supported RIFE-type models at x2.5 and above (output can differ slightly). See [Frame Interpolation](Frame-Interpolation) |
| 19 | **Shortcuts** | Change the Start/Stop key with **Edit**: hold Ctrl / Alt / Shift and press a letter, number or function key (2 to 3 keys in total) |
| 20 | **CPU / GPU** | Approximate CPU and GPU load. The GPU value is for reference only |
| 21 | **Stats readout** | The processing breakdown, shown when **Stats** is on |

---

## Control panel

While scaling, a control panel appears at the top center of the screen.

![Control panel](images/control-panel.png)

| Item | Function |
|---|---|
| **■ Stop** | Stops scaling |
| **24.0 fps** | Current presentation frame rate |
| **📷 (camera)** | Saves a screenshot to the `screenshots` folder in the settings folder |
| **🗔 (window)** | Brings Neo's GUI to the front (same as **Keep GUI on top**) |
| **—** | Hides the panel. Hover over the top center of the screen to bring it back |

---

## Reading the stats

With **Stats** on, a line like this appears at the bottom of the GUI.

```text
Input: 1920x1080 → Internal: 1920x1080 → Output: 1920x1080   Total: 33.24ms / Delay: 1 frames   Present: 24.0fps / Capture: 23.0fps
  0.77ms  [glsl] Anime4K_Restore_CNN_L.glsl
```

| Item | Meaning |
|---|---|
| **Input → Internal → Output** | Captured resolution → resolution after the filters → resolution shown on screen |
| **Total** | Measured time from a source frame arriving until it is shown, through all filters |
| **Delay** | Total divided by one source frame time, rounded down |
| **Present / Capture** | fps shown on screen / fps captured from the source window |
| **Per-filter lines** | Processing time of each filter. `[onnx]` / `[glsl]` and the backend in use are shown |

To find a heavy filter, look at the per-filter lines; the larger the number, the heavier the filter.

---

## Shortcuts (default)

| Keys | Action |
|---|---|
| **Ctrl+Alt+Z** | Start / stop scaling (can be changed) |
| **Ctrl+Alt+G** | Show the GUI |
| **Ctrl+Alt+P** | Show / hide the control panel |
| **Ctrl+Alt+Q** | Quit Neo |

---

## Notification area

From Neo's icon in the notification area you can show the GUI, start scaling, stop scaling and quit.
