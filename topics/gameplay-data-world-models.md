# Gameplay data for action-conditioned world models

In “Why Game Data Will Be the Next ImageNet,” David Klindt argues that recorded gameplay could provide large-scale training data for the planning and causal reasoning that robots need.

Game engines can synchronize frames with player actions, engine state (such as depth and velocity), and events. This gives an action-conditioned model direct examples of how actions change a scene. Commissioned sessions can also target rare interactions and failed attempts that passive footage misses. Engine state gives researchers a way to evaluate predictions quantitatively even when a generated video looks plausible.

## What remains open

The essay cites [scaling results in a single game](https://arxiv.org/abs/2411.04434) measured by training loss. Klindt proposes a different test: vary how many distinct games the model trains on and measure performance on a held-out game. Whether gains on that test transfer to physical robots is a separate question. The proposal targets planning and causal reasoning, leaving low-level motor control to other training methods.

[Original essay](https://worldmodeldata.com/insights/game-data-imagenet) · [Related note on robot learning and simulation](end-of-robot-learning.md)
