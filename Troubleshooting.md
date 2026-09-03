# Troubleshooting

[English](Home) | [日本語](ja-Troubleshooting)

## Neo does not start

- Re-extract the full package instead of copying only the EXE.
- Make sure security software has not quarantined required runtime files.
- Try a fresh folder with the default configuration.
- Check the Neo log.

## The target window is black

Some applications use rendering/capture paths that Windows Graphics Capture cannot expose normally.

Try:

- Disable hardware acceleration in the source application
- Switching the source application between windowed / borderless / fullscreen
- Disabling special overlays in the source application
- Testing another capture source to determine whether the problem is source-specific
- Checking the Neo log for WGC errors

Protected video cannot be bypassed by Neo.

## Very low FPS

See [Performance Tips](Performance-Tips). Start by lowering capture resolution and testing the chain one filter at a time.

## TensorRT is unavailable

- Confirm that the backend pack is installed under `backends/tensorrt/`
- Confirm `backend.json` is present
- Confirm the GPU is a supported NVIDIA RTX model
- Use a current compatible NVIDIA driver
- Check the Neo log
- Test the same model with DirectML

## A custom GLSL filter does not appear

- Confirm it is under the expected `shaders/` structure
- Confirm the file is a compatible GLSL shader
- Check for shader compile errors
- Reload/restart Neo if your build requires discovery at startup

## CRT Beam Simulator-Neo does not appear

Confirm:

```text
shaders/CRT/CRT Beam Simulator-Neo.glsl
```

Then see [External CRT Beam Simulator](External-CRT-Beam-Simulator).

## A preset is broken after updating

A preset may reference a model or shader that is missing or has moved. Compare the old and new file structures and restore the required custom files.

When reporting a problem, include the Neo version, GPU, Windows version, relevant preset/filter chain, and log file.
