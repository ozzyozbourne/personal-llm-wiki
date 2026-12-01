# Mixture-of-Loops Transformer

Zhu et al. rethink how a Transformer passes information when it reuses the same layers across loops. Mixture-of-Loops Attention lets later loops selectively read attention keys and values (KV) from earlier loops.

- **MoLT-R** keeps the cross-loop residual stream and adds access to KV across loops.
- **MoLT-KV** restarts from embeddings and reads earlier-loop memory from earlier token positions. Removing the dependency on a previous loop at the same token position enables single-traversal decoding with the proposed method.
- **U-MoLT** separates memory construction from prediction and skips unused decoder traversals.

## Reported results

The authors report 1.7× token efficiency for validation cross-entropy at 700M parameters versus OLMo3. In a separate latency test on roughly 113M-parameter models, U-MoLT with hybrid decoding took 996.6 ms versus 1,000.6 ms for non-looped OLMo3. Token efficiency describes how much training data it takes to reach a target loss. The latency result measures inference in a different experiment.

The open question is whether the latency result holds at larger scales and under different serving workloads.

- [Paper and code link](https://arxiv.org/abs/2611.34923)
- [Jie’s post](https://x.com/callmejie6/status/2127027374973989231)
