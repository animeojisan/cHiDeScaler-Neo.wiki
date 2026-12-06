# Upscaling

[English](Home) | [日本語](ja-Upscaling)

Neo can use both GLSL shaders and ONNX models for enhancement and upscaling. This page covers how to get a clean result, with a worked example.

---

## Capture size decides the quality

**Capture size** sets the resolution Neo captures the source window at **before** filtering. It is the most important setting in Neo and affects quality and load more than the choice of filter.

- **Auto** … captures the target at its current displayed size.
- **A fixed size** … resizes the source window's client area to that size and captures it. Pick a preset or type a value.

Each filter has a resolution where it works best. **Anime4K Restore**, for example, is not at its best on Auto or 720p, but **tightens line art crisply when captured at 1920x1080**. umzi mahou, on the other hand, often looks better at 720p than at 1080p.

If your PC is struggling, lowering the capture size prevents dropped frames.

### Filters work poorly on stretched pictures

Filters work poorly on a picture that the game or player has already stretched; it stays soft. Here is a visual novel that renders at about 720p:

![Capture size comparison](images/compare-capture-size.jpg)

- **Left:** the game window stretched to FHD (1080p), then Anime4K U+R L → lines and text stay blurry
- **Right:** captured at the game's native 720p, same filter → crisp

**Capture at the source's native resolution.** When you set a capture size, Neo resizes the window to that size before capturing.

### Many shows are produced at 720p to 810p

Many recent TV anime are delivered in 1080p but produced internally at about 720p to 810p. Anime4K Restore and similar line-cleaning filters work well on such sources.

---

## Filtering a fullscreen source on an FHD monitor

On an FHD (1920x1080) monitor there are two ways to "filter at 1080p":

1. Set the capture size to **1920x1080** and scale
2. Set the capture size to **Auto**, put the source in **fullscreen**, and apply the filter

The second is quick, and the author uses it often.

### Careful with 4K / 1440p monitors

Filtering a fullscreen source only works this way on an FHD monitor.

- Fullscreen on an FHD monitor = filtering a 1920x1080 picture
- Fullscreen on a 4K monitor = filtering **3840x2160**, which looks completely different (and is about 4x the load)

To get the same result as on an FHD monitor, either:

- set the capture size to **1920x1080**, or
- add a resize filter (for example **Spline36**) at the top of the preset, and with **Edit** set its scale to **0.50 on a 4K monitor or 0.75 on a 1440p monitor** so the picture is reduced to FHD before the other filters run

---

## GLSL or ONNX

| | GLSL | ONNX |
|---|---|---|
| Load | Relatively light | Heavier |
| Good at | Upscaling with Anime4K / FSRCNNX, resizing, sharpening, denoising, deband, CRT | AI upscaling, denoising, restoration |
| Speed depends on | The resolution processed | Model structure, input resolution, backend, GPU |

Even among HD anime filters, times differ: AnimeJaNai 9 ms, umzi mahou 6 ms, Anime4K U+R VL 5.5 ms (one example on the author's PC). Balance quality and load.

## Upscale factor and display size

A model's internal factor (x2 and so on) and the final display size are different things. Neo processes at the internal resolution and then fits the result to the screen or window with **Resize**.

Processing at a higher resolution and shrinking can look better, but processing at a needlessly high resolution only adds load.

---

## Worked example: enhancing a visual novel

A visual novel that renders at about 720p and is shown at 1.5x on an FHD screen:

1. **Set the capture size to 720p** — capture at the game's native resolution (see the comparison above).
2. **Choose an AI upscaler** — AnimeJaNai HD smooths the lines; AnimeJaNai HD Sharp is crisper still.
   - ToHeart 35mm (made for cel anime) looks grainy here.
   - Adding denoising to clean artwork erased the cheek lines and nose — counterproductive.
3. **Clean up lines with Anime4K Restore** — apply it **after** the AI upscale. Applied before, the numbers came out ragged.
4. **Add sharpening** — stacking three sharpeners made the edges glare. For anime art, **aWarpSharp3** alone tightens the lines.

![Visual novel result](images/compare-novel-game.jpg)

The final chain is **AnimeJaNai HD Sharp → Anime4K Restore → aWarpSharp3**: upscale 2x and refine, then shrink to FHD. Jaggies disappear, text and lines get crisp, and fine cheek lines and hair details survive.

The keys are **capture size, filter order, and not overdoing it**. There is no single right answer, so adjust to taste.

---

## Choosing a model

No single model is best for every video. Anime, live action, compressed streams and high-quality sources each suit different filters.

- Start with a light filter, and add processing only when the improvement is clear
- For what each preset suits, see [Filters and Presets](Filters-and-Presets#standard-presets)
