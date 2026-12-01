# LLM inference engine from scratch

Eason Huang built an inference engine and recorded each optimization in a separate commit. On an RTX 3060, he reports aggregate throughput rising from 150 to 2,143 tokens/s, versus 2,176 for vLLM and 2,187 for SGLang in his setup.

| Optimization | Reported throughput change |
| --- | --- |
| Flash attention kernel | 222 → 577 tokens/s |
| Paged KV cache | 577 → 1,315 tokens/s |
| torch.compile | 1,451 → 2,143 tokens/s |

A KV cache reuses keys and values for previous tokens. Paging manages that cache in blocks. These reported results are specific to Huang’s benchmark.

- [Original thread](https://x.com/GuyOnWifi/status/2127794447152795796)
- [Related inference tuning note](autoscientist-inference-tuning.md)
