---
title: "Real-time video AI for endoscopy"
excerpt: "Getting an AI overlay to keep up with live endoscopy video, from 25 ms a frame down to 2 ms."
collection: portfolio
---

**The problem.** An AI overlay on live endoscopy video is only useful if it keeps up with the camera. At 20 frames per second, each frame has a budget of 50 ms for everything.

**What changed.** I rebuilt the rendering service in two steps:

| Version | Time per frame |
|---|---|
| OpenCV | 25 ms |
| CuPy | 10 ms |
| Custom CUDA kernels | 2 ms |

This was part of a larger product, which I worked on with a team of 4–5 data scientists through to its release.

**Tools.** CUDA C/C++, CuPy, pybind11, TensorRT, ONNX.
