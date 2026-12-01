# TimeTravelContainer

NVIDIA researchers built a rootless runtime for branching a live tool session. It forks processes, memory, filesystem, and internal network state using gVisor’s userspace kernel. Branches share unchanged data through copy-on-write, so an agent can compare alternatives from the same starting point without relaunching a tool or serializing its entire memory to disk.

## Reported results

- In MAGE with Cadence Innovus, cloning fell from 86.5 seconds to 1.03 seconds (84.1× faster), and concurrent instances used 31–72% less resident memory.
- In EvoDRC with KLayout, larger designs saw 8–9.4× end-to-end speedups in the reported experiments.

The results describe electronic design automation workloads. A practical question is how much benefit remains when branches modify a large fraction of shared state or rely on external services.

- [Paper](https://arxiv.org/html/2611.32255v1)
- [Source repository](https://github.com/NVlabs/TimeTravelContainer)
