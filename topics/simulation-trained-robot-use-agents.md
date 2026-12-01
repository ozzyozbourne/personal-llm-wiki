# Training reasoning models in simulation to use real robots

Tang et al. post-trained an open-weight 27B reasoning model with reinforcement learning on simulated LIBERO and RoboDojo tasks. This robot-use training used no demonstrations. The model observes the scene and outputs the next end-effector pose, meaning the target position and orientation of the robot's gripper.

## Reported results

- **LIBERO:** 74.4% success after training, up from 1.6% for the base model.
- **Physical dual-arm robot:** 60% success in the reported trials, versus 0% for the base model.
- **LIBERO-Pro, new tasks in familiar scenes:** 57.4% success versus 0.75% for the demonstration-fine-tuned π₀.₅ baseline.
- The authors found no measurable degradation across nine reasoning, coding, and vision benchmarks.

## Why it matters

The experiments provide a concrete sim-to-real example for the approach discussed in [Kyle Vedder’s robot-learning essay](end-of-robot-learning.md). Simulation lets the policy learn from rewards across many attempts. In DAgger, an expert supplies the action to take in states the policy visits. The open question is how broadly the reported transfer extends to other robots, environments, and longer tasks.

- [arXiv paper](https://arxiv.org/abs/2611.18562)
- [alphaXiv](https://www.alphaxiv.org/abs/2611.18562)
