# TensorOrbit learned simulator

TensorWorld announced TensorOrbit, a learned simulator that takes a scene photo and a robot gripper trajectory and predicts how objects respond to contact, including movement, deformation, and slipping.

## What TensorWorld reports

- A 116.8-second simulated rollout of a robot framing a photo.
- A closed-loop demonstration where a coding agent tests a robot policy in TensorOrbit, observes the outcome, and revises the policy for the next simulated trial.
- About 10 seconds to turn one photo into an interactive world, versus 3 hours and 42 minutes for a coding agent to reconstruct the same scene in a classical simulator. This is a company-reported scene setup comparison.

## Why it matters

TensorOrbit is a concrete example of the learned simulator approach discussed in [The End of Robot Learning](end-of-robot-learning.md). The key open question is whether policies improved in TensorOrbit also improve on physical robots, especially when contact conditions differ from the examples shown.

[TensorWorld’s announcement and demos](https://x.com/TensorWorldAI/status/2127225895069098411)
