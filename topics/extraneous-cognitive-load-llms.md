# Extraneous cognitive load in LLMs

Arushi Gupta, Sheng Liu, and James Zou introduced CogLoadBench to measure how presentation affects LLM reasoning while holding the problem and answer fixed. It covers contextual reasoning, math, and analogies. The test varies distractor presence, distractor similarity, competing tasks, fact order, and whether part of a question is left implicit.

The authors report that competing distractors and harder-to-follow reasoning paths often hurt accuracy. In one example from Gupta’s thread, shuffling math problem facts reduced accuracy from 90% to 55%. The thread reports similar effects in long-context question answering on contracts (CUAD) and scientific papers (QASPER).

The paper also proposes an activation-based Extraneous Load Score. The authors report that steering activations toward lower-load directions at inference improved average performance in their experiments.

## Why it matters

A retrieval pipeline can supply the right facts and still make the answer harder to find. This suggests evaluating the same question with the same evidence in different orders and with closely related distractors. How well do those effects predict failures in production retrieval systems?

- [Paper](https://arxiv.org/abs/2611.33197)
- [Gupta’s X thread](https://x.com/arushixgupta/status/2127473890008207532)
