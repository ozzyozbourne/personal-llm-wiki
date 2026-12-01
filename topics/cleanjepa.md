# CleanJepa training optimizations

Fox profiled LeWM training on an NVIDIA T4 and reported that small matrix multiplications underused Tensor Cores, while normalization and modulation incurred memory traffic. FP16 AMP and fused AdamW reduced step time from 616 to 231 ms. Adding torch.compile brought it to 186 ms in that setup.

Further changes included computing AdaLN action projections once per frame before broadcasting to patches, using seven-point Gauss–Hermite quadrature for SIGReg, and batching video preprocessing on the GPU. The reported timings are specific to the LeWM setup.

- [Original post](https://x.com/qian_crypto/status/2127743024675557384)
- [CleanJepa PyTorch repository](https://github.com/HappyFox001/CleanJepa)
- [Related world-model experiments](supermimic-speedrun.md)
