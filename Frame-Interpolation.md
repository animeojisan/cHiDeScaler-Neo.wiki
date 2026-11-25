# Frame Interpolation

[English](Home) | [日本語](ja-Frame-Interpolation)

Neo supports frame-interpolation filters including RIFE and DRBA, with interpolation multipliers of x2, x2.5 and x3 through x15 in supported configurations.

## Using NeoRIFE for animation and live action

**Animation.** NeoRIFE smooths background pans while reducing flicker around overlaid subtitles and UI. DRBA is useful for preserving the timing of drawings held for two or three frames.

**Live action.** Tracking shots and subjects moving across the frame appear smoother. Edges can still distort when a moving object reveals a previously hidden area, such as a hand passing in front of a face.

See the [built-in ONNX model table](Built-in-ONNX-Filters) for the preset choices.

Higher multipliers increase the number of generated frames and therefore increase GPU cost. They also make interpolation artifacts easier to notice in difficult scenes such as subtitles, UI elements, occlusion, and fast cuts.

## DRBA

DRBA is intended for animation-oriented interpolation where preserving the characteristic held-frame timing of 2s/3s animation is important.

It is a different goal from making every movement maximally smooth. Users who specifically want continuously smooth motion will usually prefer a RIFE-style interpolation approach.

## Output frame rate

The FPS cap limits the input rate before filtering and interpolation. Multiply the accepted input rate by the interpolation factor to get the target output rate.

|Effective input|Factor|Target output|
|-|-|-|
|24 fps|x2.5|60 fps|
|8 fps|x15|120 fps|
|24 fps|x15|360 fps|

At x15, Neo generates up to 14 intermediate frames per pair. The presentation rate in Stats and the monitor refresh rate measure different things. With VSync enabled, presentation can wait for the display. Check VSync when testing targets above the monitor refresh rate.

## Boost and low input rates

The Boost checkbox beside the multiplier speeds up supported RIFE models at x2.5 and above. It is available with DirectML, NeoRTX, NeoAMD and NeoARC. The output can change slightly. Use Stats with the same clip and multiplier to compare.

With supported Lite models in NeoRTX, Boost handles a detected cut by displaying the earlier frame for the first half of the interval and the later frame for the second half. This avoids blending two different scenes across the cut.

At 8 fps, a normal input interval is 125 ms. Version 0.99.7.1 fixes a timing check that could treat this interval as an interruption and repeatedly discard intermediate frames. If a low cap causes periodic stutter, update the main application to v0.99.7.1. The existing backend pack can be kept.

## Performance

Interpolation can be one of the heaviest operations in a chain. If it is too slow:

* Lower capture resolution
* Lower interpolation multiplier
* Use a lighter interpolation model
* Reduce other ONNX stages
* For supported RIFE and DRBA models on GeForce RTX 30, 40 or 50 series, select [NeoRTX](ONNX-Backends)
