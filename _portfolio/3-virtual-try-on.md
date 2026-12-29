---
title: "Virtual try-on with a cross-modal transformer"
excerpt: "A generative system of about 500M parameters, implemented from research papers."
collection: portfolio
---

**The problem.** Show a person wearing a garment they have not put on, using only images.

**What I did.** I implemented a cross-modal vision transformer over three modalities, a U-Net generator, and a SPADE-style ResNet generator with a multiscale discriminator. I trained Wasserstein GANs and compared hinge, WGAN and LSGAN losses.

**Tools.** PyTorch, AWS EC2.
