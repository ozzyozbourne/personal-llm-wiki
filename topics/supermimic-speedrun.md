# SuperMimic Speedrun and world-model architecture

Bangzhe Huang and Ziming Liu of MetaCircle AI tested architecture changes across humanoid motion tracking, physical prediction, and video generation. Their common design choice was to process distinct input signals separately before letting them interact.

- **SuperMimic:** At equal training time, the revised architecture raised reported return from 0.897 to 0.938. With further engineering optimizations, it matched the original three-hour run in 26.6 minutes on one H100 (about 7× faster).
- **V-JEPA experiment:** The authors report that collision prediction accuracy on CLEVRER rose from 59% to 86%.
- **DIAMOND experiment:** The authors report an 18.4% reduction in Fréchet Video Distance (FVD).

The speedrun and equal-time comparison answer different questions. The former includes engineering optimizations, while the latter isolates the architecture change in the authors' setup. [The ROBOCON MuJoCo demo](robocon-mujoco-digital-twin.md) is a related example of a system using a SuperMimic locomotion policy.

- [Technical write-up](https://metacircleai.github.io/better-world-models/)
- [Liu’s announcement](https://x.com/ZimingLiu11/status/2126339609324109845)
