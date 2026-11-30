# Embo Cortex

Logged November 30, 2026 · Robotics and embodied AI

## What it is

Cortex is Embo’s 35-billion-parameter multimodal transformer for humanoid robot control. Embo pretrained it on internet video and other data and post-trained it using its own humanoid fleet. It runs in the cloud at 30 Hz, mapping camera and sensor inputs to poses for a controller that balances the robot.

## Why it’s worth keeping

Embo showed a robot combining walking and manipulation in minute-long chores, such as moving a bowl from a cabinet to a dishwasher and back. It also showed the robot recovering after a bottle fell. Across more than 40 tasks in its test environment, Embo reported that average success improved predictably as training compute increased over a 400× range.

## Open questions

How well does Cortex generalize to unfamiliar rooms and objects? How reliable is cloud control outside Embo’s test environment? As of November 30, Embo had published a technical write-up and demos. I found no public weights, source repository, or open-source license.

## Sources

- [Embo’s technical announcement and demos](https://embo.com/cortex)
- [Danijar Hafner’s original X thread](https://x.com/danijar/status/2127454824325410938)
- [Bruce Radley’s X post, labeled as a paid partnership](https://x.com/bruceradley/status/2127458650063298657)
