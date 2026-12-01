# SpatialToM benchmark

Yining Hong and coauthors introduce a benchmark for reasoning about what other embodied agents can see, know, and do in a shared environment. The announcement describes 1,172 questions across 14 task types.

- **Perception:** Infer viewpoints, transform reference frames, and reason about visibility and occlusion.
- **Cognition:** Attribute knowledge, infer hidden information from actions, and revise beliefs as evidence changes.
- **Action:** Give route guidance, select information to share, and coordinate with other agents.

For example, a partner who inspects an opaque cabinet and walks away empty-handed provides a clue about what is inside, even when the observer cannot see into it. The benchmark offers a way to test whether a model can use evidence from another agent’s perspective when answering or coordinating.

- [Paper](https://arxiv.org/abs/2611.36849)
- [Project page](https://spatialtom-bench.github.io/)
- [Announcement](https://x.com/yining_hong/status/2127607407698477155)
