# Geometric imprinting in pretraining

Michael Poli reports that several language model families share aspects of their hidden-state geometry across depth and sequence positions. Geometric imprinting transfers this structure from an older model into a new pretraining run without full-corpus distillation.

In a fixed tokens-per-parameter scaling experiment, the team reports effective compute multipliers of about 1.5× overall and up to 2× on code. These are estimates from the tested scaling ladder. The team also reports larger gains on associative-recall tokens.

Related: [Architecture as an optimization prior](architecture-as-optimization-prior.md) and [multimodal alignment with text JEPA](text-jepa-multimodal-alignment.md).

- [Announcement](https://x.com/MichaelPoli6/status/2127810114673598761)
- [Technical report](https://t.co/RM5tRJWpe1)
