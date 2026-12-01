# Continuous Memory Machine and Plastic CTM

Sakana AI extends its Continuous Thought Machine (CTM) along two paths for memory and adaptation.

- **Continuous Memory Machine (CMM):** A Transformer updates short-term state used by neuron-level models and a long-term store that can be read later. Sakana reports better performance than baselines such as Gated DeltaNet and the Differentiable Neural Computer on its memory and adaptation tasks. Attention patterns offer clues about when the model writes to or retrieves long-term memory.
- **Plastic CTM:** Neuron synchronization drives fast weight updates during inference. In a comparison of 15 plastic recurrent models across five benchmarks, Sakana reports that some benchmarks were saturated and that some models made little use of their plasticity.

## Why it matters

The projects offer two ways for a recurrent model to adapt within a sequence: updating memory state or changing fast weights. An open question is how much these mechanisms help on longer, less controlled tasks.

- [Research overview and release links](https://pub.sakana.ai/cmm)
- [CMM paper](https://arxiv.org/abs/2610.07907)
- [Plastic CTM paper](https://openreview.net/forum?id=8z0trg6tku)
- [Announcement](https://x.com/SakanaAILabs/status/2127383746383130663)
