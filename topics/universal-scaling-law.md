# Universal scaling law

Zhiqi Bu and coauthors extend scaling laws from predicting final training loss to estimating how metrics evolve throughout a run. They test the framework on language and multimodal models, covering loss, evaluation metrics, and parameter norms.

## How it works

An endpoint scaling law anchors the metric’s absolute value. Scaling collapse aligns normalized curves from runs at different scales and estimates their shape between checkpoints. The authors use convex optimization theory to guide the alignment, including how to scale hyperparameters and account for an offset in training progress.

## Why it matters

A well-calibrated trajectory can help estimate when a run will reach a target and identify when observed progress deviates from expectations. The practical question is how much calibration data you need for a new architecture, optimizer, or evaluation metric.

[Preprint by Bu et al.](https://arxiv.org/abs/2611.35517)

[Zhiqi Bu’s announcement thread](https://x.com/woodyx218/status/2127490205208948914)
