# RADS for diffusion memorization

Karnik and coauthors propose Reachability-Aware Diffusion Steering (RADS) to reduce the chance that a text-to-image model reproduces a training image. They treat denoising as a sequence of states and learn a value function that estimates future memorization risk along that sequence.

A controller trained offline with constrained reinforcement learning adjusts the caption embedding during sampling. The pretrained image generator's weights stay fixed. The authors report a better trade-off between image similarity to training examples (SSCD), image quality (FID), and prompt alignment (CLIP) than the inference-time baselines they tested.

An open question is how reliably the risk estimator and controller transfer to other generators and prompt distributions.

- [Paper](https://arxiv.org/abs/2603.00140)
- [Karnik’s NeurIPS announcement](https://x.com/SathwikKarnik/status/2127294354100486338)
