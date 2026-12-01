# AgentBox for multi-agent research

AgentBox is Meta FAIR’s Apache 2.0 distributed container orchestrator for multi-agent systems research. Michael Kuchnik says its design grew out of the team’s experience with AIRA 2 and AIRA 3.

It uses rootless Apptainer containers to isolate agent workloads and Monarch to coordinate workers. The project supports local execution and Slurm clusters on Linux. Local macOS containers run through Lima. Researchers can interact with workers through commands, files, or out-of-band communication.

## Why it matters

AgentBox gives researchers a way to run multi-agent experiments on shared HPC infrastructure. The project documents an evolving API. A related wiki note, [TimeTravelContainer](timetravelcontainer.md), covers live branching of an individual tool session.

- [Repository and documentation](https://github.com/facebookresearch/agentbox)
- [Kuchnik’s announcement](https://x.com/MichaelKuchnik/status/2127474179893010718)
