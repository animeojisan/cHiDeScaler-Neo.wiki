# DirectML and TensorRT

[English](Home) | [日本語](ja-DirectML-and-TensorRT)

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

Place the separately distributed TensorRT backend files in:

```text
backends/tensorrt/
```

A valid pack contains `backend.json` and the required TensorRT / CUDA provider components.

## Engine generation

TensorRT engines are generated on the user's PC for a specific combination of GPU, model, resolution, and profile. The first run can therefore take longer.

Do not assume an engine generated for one GPU can be copied to a different GPU generation.

## Fallback

Models that cannot use the TensorRT path may use DirectML instead, depending on the current Neo build and model compatibility.

## Which should I use?

Use **DirectML** when compatibility and simplicity are most important.

Try **TensorRT** when you have a supported NVIDIA RTX GPU and need more ONNX performance.
