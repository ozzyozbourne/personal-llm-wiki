# Cléo robot development agent

Cléo keeps a frontier agent outside the real-time control loop. From an observation of the physical scene, it reconstructs a simulation, generates demonstrations without task-specific human demos, and trains a fast student policy. The teacher addresses student failures in simulation, while physical rollouts inform changes to the simulator. The frozen student then controls the robot independently.

The team reports over 100× lower control latency than direct frontier-model control in its setup. The practical question is how much offline development time and real-world iteration the method needs for a new task.

- [Project write-up and demos](https://cleo.blog/)
- [Wenli Xiao’s announcement](https://x.com/_wenlixiao/status/2127845916606660813)
- [Related sim-to-real guide](sim-to-real-gap-toru-lin.md)
