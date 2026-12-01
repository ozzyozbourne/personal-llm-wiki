# RoboDojo simulation and evaluation lessons

The RoboDojo team audited its simulator and all 54 task scoring rules after community feedback, then released RoboDojo Verified. The team reports that scores and rankings stayed largely consistent in a paired-layout comparison across 13 solutions.

## Findings

- Verify what the physics engine uses at runtime. PhysX applied the intended friction coefficient of 0.5 despite stale asset settings. A separate mass override did leave rotational inertia unchanged and was fixed.
- Test sustained contact. Repeated close commands restarted gripper interpolation and weakened the grip. After the fix, the final-to-initial grip-force ratio rose from 0.300 to 0.998 in the team's test.
- Tune contact behavior as a system. Matching physical parameters alone did not resolve penetration or rebound artifacts. Collision geometry, actuator drives, and solver settings also mattered.
- Audit success criteria separately from physics. The team refined task rules and added rubrics for selected cases.

Related: [Simulation-trained robot-use agents](simulation-trained-robot-use-agents.md), which used RoboDojo tasks for training.

- [Report](https://robodojo-benchmark.com/report/simulation-lessons)
- [Simulation and reward debugging prompts](https://robodojo-benchmark.com/report/simulation-lessons#prompts)
- [Benchmark repository](https://github.com/robodojo-benchmark/RoboDojo)
