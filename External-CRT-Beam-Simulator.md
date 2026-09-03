# External CRT Beam Simulator

[English](Home) | [日本語](ja-External-CRT-Beam-Simulator)

Neo supports an **external CRT Beam Simulator filter** that can be added without permanently bundling the filter into the normal application package.

This is different from ordinary spatial CRT shaders such as geometry, mask, scanline, or curvature effects. A CRT Beam Simulator is a **temporal / refresh-cycle effect** that simulates the scanning behavior of a CRT electron beam.

## Installing the Neo CRT Beam filter

Place the compatible Neo filter file at:

```text
shaders/CRT/CRT Beam Simulator-Neo.glsl
```

When a compatible build of Neo detects the file, **CRT Beam Simulator-Neo** appears in the normal filter picker and can be added to a filter chain.

If the file is not present, the established normal GLSL / ONNX processing path remains unchanged.

## Filter-chain behavior

Neo does not silently reorder the Beam filter. It runs at the position selected by the user.

This matters because picture-processing filters and CRT simulation do not always produce the same result when their order is reversed.

A practical starting point is:

```text
Source
  ↓
Denoise / Deband / Upscale / other picture processing
  ↓
CRT Beam Simulator-Neo
  ↓
Optional CRT mask / appearance shader
  ↓
Display
```

The ideal order can still depend on the intended effect.

## High-refresh-rate display recommended

This filter is intended for high-refresh-rate displays.

For 60 fps content:

- **120 Hz** gives a 2:1 native-refresh / simulated-refresh ratio and is a practical minimum.
- **240 Hz** provides more temporal resolution and generally gives a stronger motion-clarity benefit.
- Higher refresh rates provide still more room for the simulation.

The upstream CRT Beam Simulator documentation describes approximately 50% motion-blur reduction at 120 Hz for 60 fps content, 75% at 240 Hz, and 87.5% at 480 Hz under appropriate conditions.

## Important

A Beam Simulator is not the same thing as frame interpolation. It does not generate intermediate motion frames like RIFE.

It also does not automatically turn an LCD/OLED into a physical CRT. The result depends on monitor refresh rate, panel behavior, frame pacing, source frame rate, and shader settings.

## Parameters

When the compatible Neo Beam filter is loaded, its available shader parameters should be exposed through the normal filter-parameter UI.

If the filter does not appear in the picker:

1. Confirm the exact file path.
2. Confirm the file name is `CRT Beam Simulator-Neo.glsl`.
3. Restart/reload Neo if required by the build you are using.
4. Confirm you are using a Neo version that supports the external Beam filter.
5. Check the Neo log for shader-discovery or compilation errors.

## Upstream project

The CRT electron-beam simulation concept used here is based on the open-source Blur Busters CRT Beam Simulator project:

- [Blur Busters CRT Beam Simulator](https://github.com/blurbusters/crt-beam-simulator)

See [Credits and Licenses](Credits-and-Licenses) for attribution and licensing notes.
