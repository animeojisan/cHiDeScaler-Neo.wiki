# Getting Started

[English](Home) | [日本語](ja-Getting-Started)

## Requirements

- Windows 10 / Windows 11 (64-bit)
- A GPU that supports DirectX 12 (DirectML). Integrated GPUs (iGPU) can run the lighter filters
- A window that Windows Graphics Capture can capture (media players, browsers, games and so on)

For more speed you can add a pack for your GPU later (NeoRTX / NeoAMD / NeoARC / TensorRT). Check that the main app works on its own first.

---

## Download and launch

There is nothing to install.

1. Open the [GitHub Releases](https://github.com/animeojisan/cHiDeScaler-Neo/releases). The top entry (**Latest**) is the newest version.
2. Under **Assets**, download `cHiDeScaler-Neo-vX.X.X.zip`.
   - The `...Backend-Pack.zip` files are optional speed-up packs. Neo works without them, so you do not need them at first.
3. Right-click the ZIP → "Extract All", and extract it to any writable folder.
4. Double-click `cHiDeScaler-Neo.exe` in the extracted folder.

> **Keep the folder layout as it is.** Presets refer to `models`, `shaders`, `backends` and other folders next to the EXE. Moving only the EXE somewhere else breaks it.

### Desktop shortcut

Right-click `cHiDeScaler-Neo.exe` → "Show more options" → "Send to" → "Desktop (create shortcut)".

---

## Basic usage

![Basic GUI](images/gui-basic-en.png)

1. Open the window you want to enhance (a media player, a browser, etc.).
2. Start Neo and **click the window you want to scale**. Its name appears under **Target**.
3. Pick a preset. Light presets such as **Anime4K Restore S** or **FSRCNNX** are a good start.
4. Click **Scale** (or press **Ctrl+Alt+Z**). The filtered picture appears.
5. To finish, click **Stop** on the control panel at the top center of the screen, or press **Ctrl+Alt+Z** again.

While scaling, you can keep using the source window with the mouse (play, pause, seek and so on).

### Three settings worth knowing first

| Setting | In short | More |
|---|---|---|
| **Display: Fullscreen / Windowed** | Scale to the full screen, or into a window of any size | [Interface and Controls](Interface-and-Controls) |
| **Capture size** | The resolution Neo captures at before filtering. It affects quality and load more than anything else | [Upscaling](Upscaling#capture-size-decides-the-quality) |
| **Frame interpolation** | Generates in-between frames (x2.5, x5 and so on) for smoother motion | [Frame Interpolation](Frame-Interpolation) |

### Tips for the first run

- Start with a light preset and check that capture, display and mouse input all work.
- Then try heavier ONNX filters (AnimeJaNai and others) and higher interpolation factors.
- If it gets heavy, see [Performance Tips](Performance-Tips).
- If a paid streaming service shows a black screen, see the [FAQ](FAQ#paid-streaming-video-is-black).

---

## Optional: add a backend pack

The right pack for your GPU makes ONNX filters and frame interpolation several times faster.

| GPU | Pack | Copy into |
|---|---|---|
| GeForce RTX 30 / 40 / 50 | NeoRTX-Backend-Pack | `backends\neortx\` |
| Radeon RX 9000 (RDNA 4) | NeoAMD-Backend-Pack | `backends\neoamd\` |
| Intel Arc A / B | NeoArc-Backend-Pack | `backends\neoarc\` |

Copy the **contents of the ZIP**, not the folder itself, or Neo will not detect it. See [ONNX Backends and Optional Packs](ONNX-Backends).

---

## Updating

Neo is portable, so the safest way is to extract the new version to a separate folder, check it, and then switch over.

- Your presets are stored in `presets.json` and your settings in `settings.json`. Copy them to the new folder to keep them.
- Copy any models, shaders or backend packs (the contents of `backends`) you added yourself, as needed.
- When a small fix is announced as "replace only `cHiDeScaler-Neo.exe`", replacing the EXE is enough.

## Uninstalling

Quit Neo and delete the `cHiDeScaler-Neo` folder. Neo uses no installer and writes nothing to system folders.

If you turned on **Start in notification area** (auto-start at Windows sign-in), turn it off first.
