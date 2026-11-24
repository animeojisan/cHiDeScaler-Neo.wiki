# FAQ

[English](Home) | [日本語](ja-FAQ)

## Does it work with integrated graphics (iGPU)?
Yes. For example, on the integrated GPU of a Core i3-9100, a 1080p/24 fps capture can run Anime4K_Restore_CNN_S without frame drops.

## Does Neo require an NVIDIA GPU?
No. The standard DirectML path targets broader Windows GPU compatibility. For faster processing of supported models on GeForce RTX 30, 40 and 50 series, the optional [NeoRTX pack](ONNX-Backends) is the first choice.

## Can I add my own ONNX / GLSL filters?
Compatible ONNX models and mpv-compatible GLSL shaders can be added.

## Can Neo load external Libretro `.slangp` presets?
Yes. Neo scans external presets placed under `slangp/`. Retro Crisis GDV-NTSC is one example. See [Installing Retro Crisis GDV-NTSC](Retro-Crisis-GDV-NTSC).

## Is HDR supported?
Neo currently targets SDR processing and output.

## Is CRT Beam Simulator-Neo bundled with Neo?
Yes. **CRT Beam Simulator-Neo is a built-in Neo filter.** No separate shader download or manual installation is required.

## Does CRT Beam Simulator-Neo replace CRT Geom or mask shaders?
No. Beam simulation is a different temporal effect and can be combined with spatial CRT appearance shaders.

## Is Neo portable?
Yes. Keep the package folder structure intact.
