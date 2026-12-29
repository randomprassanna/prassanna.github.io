---
title: "Label-efficient learning for 3D brain CT"
excerpt: "Pretraining 3D networks on unlabelled head CT scans, so that segmentation needs fewer expert annotations."
collection: portfolio
---

**The problem.** Outlining a bleed on a 3D head CT takes an expert a long time, so labelled data is scarce. Unlabelled scans are far easier to come by.

**The approach.** Hide parts of each scan, train a 3D network to fill them in, then fine-tune that network on a small labelled set. I use SparK-style masked-image modelling with an nnU-Net encoder, and compare it with training from scratch.

**Status.** A full paper on this work is under review at MIDL 2027. I'm also adapting LeJEPA, a joint-embedding method, to 3D medical images.

**Tools.** PyTorch, nnU-Net, multi-GPU training on H100s.
