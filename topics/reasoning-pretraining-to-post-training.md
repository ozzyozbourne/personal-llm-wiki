# Understanding Reasoning from Pretraining to Post-Training

Shen et al. use chess to study how pretraining affects reinforcement learning with verifiable rewards. Their pipeline pretrains 5M–1B parameter models on human games, fine-tunes on synthetic reasoning traces, and then applies RL on chess puzzles.

At a fixed RL compute budget, pretraining loss predicted post-RL performance in the study. More pretraining tokens also made reward improve faster during RL. On easier puzzles, RL amplified correct moves already favored by supervised fine-tuning. On harder puzzles, it increased the probability of correct moves that the supervised policy rarely chose.

A separate 1B math-domain experiment showed a similar relationship between longer pretraining and faster or better RL outcomes. How widely this holds outside the tested domains and model sizes is open.

- [Paper](https://arxiv.org/abs/2607.16097)
- [Related scaling laws note](universal-scaling-law.md)
