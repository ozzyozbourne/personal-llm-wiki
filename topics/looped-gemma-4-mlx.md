# Looped Gemma 4 in MLX

Tim Messerschmidt ported Jason Titus’s recurrent-depth approach to Gemma 4 26B-A4B in MLX. Six of 30 layers can run up to three times per token. The 128 routed experts stayed frozen. Adapter training updated 14 million parameters in 11 minutes and peaked at 19.74 GB on an M5 Pro with 64 GB.

On a 30-question reasoning slice, the author reports 10/30 → 23/30 correct, mean thinking tokens of 1,316 → 558, and 20 → 6 token-cap truncations. Questions finished 1.62× faster despite slower raw decoding. Speculative decoding with the existing Gemma drafter reached a reported 65.28 tokens/s and 2.16× speed per prompt versus the unmodified model without drafting.

The evaluation was exploratory. An adapter-only run with looping disabled would help isolate the effect of recurrent depth.

- [Code, write-up, and adapter](https://github.com/SeraphimSerapis/gemmaloop)
- [Original thread](https://x.com/SeraAndroid/status/2127811904504484273)
- [Related MoLT note](mixture-of-loops-transformer.md)
