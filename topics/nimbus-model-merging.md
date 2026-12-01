# Nimbus and Bézier manifolds for model merging

Abhiram Iyer, Mark T. Harnett, and Sarthak Chandra ask whether independently initialized models trained on different tasks can be connected through a region of weight space where individual models handle multiple tasks.

## How Nimbus works

Straight interpolation can give poor results when specialists learn different internal features. Nimbus learns a curved Bézier manifold over a simplex whose vertices correspond to the specialists. It shares corrections among interactions of the same order. The authors report that learning corrections for three interaction orders was sufficient in their experiments.

## Why it matters

A point on the learned manifold gives a single candidate multitask model. Sampling several points lets you form an ensemble. In vision and language experiments, the authors report that these ensembles degraded more gracefully under input and weight perturbations, with the largest gains in negative log-likelihood and calibration error.

For continual learning, the geometry suggests that weights capable of new and old tasks can coexist near one another. An open question is how to reach those weights through sequential updates when earlier tasks or separately trained specialists are unavailable.

## Sources

- [The Marauder’s Map preprint](https://arxiv.org/abs/2611.33353)
- [Iyer’s X thread](https://x.com/abhiramiyer/status/2127477476691521739)
