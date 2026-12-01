# The End of Robot Learning and The Last Research Agenda

Kyle Vedder argues that robotics may follow the LLM training pattern: build a general policy through large-scale imitation learning, then improve reliability with reinforcement learning (RL) in a traditional physics simulator, using real-world data to inform simulation and testing the resulting policy on real robots. This is the essay's forecast.

## Why the choice of environment matters

- **Real-world RL** gets feedback from actual physics, but rollouts take time and resetting complex scenes consistently is hard.
- **Learned simulators** can produce realistic video while getting contact physics wrong. Vedder points to a demo where a bag handle moves before the robot touches it.
- **Traditional physics simulators** support repeatable parallel trials. Contact, deformable objects, visual fidelity, and transfer to real robots remain hard. Vedder expects coding agents and stronger pretrained policies to help close that gap.

## How this relates to DAgger

DAgger asks an expert what action to take in states the current policy visits. A human operator can demonstrate how to recover a slipping bowl. RL can instead score the result of repeated attempts, such as whether the bowl ends up in the dishwasher. Vedder's concern is the cost of supplying expert corrections across every new task. A policy can use both stages: expert corrections to learn a workable behavior, then simulated RL to improve it.

The practical question is whether better scores in simulation translate to higher success rates on real, long-horizon tasks with varied objects and contacts.

## Sources and related notes

- [Kyle Vedder's essay](https://vedder.io/misc/end_of_robot_learning.html)
- [Original DAgger paper](https://proceedings.mlr.press/v15/ross11a.html)
- [Embo Cortex](embo-cortex.md)
