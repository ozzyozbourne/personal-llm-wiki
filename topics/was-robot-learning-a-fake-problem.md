# Was Robot Learning a Fake Problem?

Max Simchowitz argues that general-purpose models can already contribute spatial reasoning, planning, and code generation to robot control. He questions whether improving specialized action prediction on narrow benchmarks is the best route to general robotic competence. His example is an agent that writes code which invokes robot controllers.

Simchowitz still expects robot action data to improve performance, throughput, and reliability. His earlier control-theory work illustrates the research trap he is pointing at: it studied the approach to optimal performance after assuming stability, even though reaching stable control quickly was often the practical problem.

## Related questions

- Which parts of a robot task can a general-purpose model handle through code, and which still need a dedicated policy trained on action data?
- [Kyle Vedder’s essay](end-of-robot-learning.md) proposes imitation pretraining followed by simulated RL. These ideas could fit different layers of a system: a general model plans or writes code while a specialized controller handles execution.

[Original essay by Max Simchowitz](https://muchnoise.substack.com/p/was-robot-learning-a-fake-problem)
