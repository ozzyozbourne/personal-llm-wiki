# Transferring Architecture as an Optimization Prior

Vighnesh Subramaniam, Boris Katz, and Brian Cheung ask whether one architecture can shape how another learns before supervised training begins.

The method initializes a target network by aligning its representation geometry with that of a frozen, randomly initialized guide. The alignment uses unlabeled inputs. The guide supplies a pattern of relationships between inputs, such as which examples start out close in representation space.

The authors report better downstream performance when shallow targets align to deeper guides and when coarse-resolution targets align to fine-resolution guides. This suggests that some benefits associated with depth or resolution can be encoded in initialization while keeping the target architecture intact. An open question is how well the gains transfer to other architectures and whether they justify the extra initialization cost.

[NeurIPS 2026 paper](https://arxiv.org/abs/2611.34816)

## Author’s thread

Subramaniam reports that alignment on Gaussian noise still helped and that coarse-patch ViTs benefited from a randomly initialized guide with finer patches.

[Author’s thread](https://x.com/su1001v/status/2127450333349851164)
