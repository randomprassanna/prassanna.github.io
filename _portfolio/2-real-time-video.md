---
title: "Real-time video AI for endoscopy"
excerpt: "Cut per-frame rendering from 25 ms to 2 ms with custom CUDA kernels in a live medical video application."
collection: portfolio
---

**The problem.** An AI overlay on live endoscopy video is only useful if it keeps up with the camera. At 20 frames per second, each frame has a budget of 50 ms for everything.

**What I did.** I rebuilt the rendering service in two steps:

| Version | Time per frame |
|---|---|
| OpenCV | 25 ms |
| CuPy | 10 ms |
| Custom CUDA kernels | 2 ms |

I also led the team of 4–5 data scientists that released the product, and owned its production models and inference pipeline.

**Tools.** CUDA C/C++, CuPy, pybind11, TensorRT, ONNX.
