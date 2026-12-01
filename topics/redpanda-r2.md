# Redpanda R2

Redpanda introduced R2 as a shared runtime for its Streaming and SQL products. It uses C++23 coroutines and one reactor per core, with interchangeable completion sources for Linux, macOS, and deterministic simulation.

## Engineering details

- The simulator uses virtual time and seeded I/O scheduling so failures can be replayed. Redpanda uses TLA+ to check concurrency designs, Lean for arithmetic proofs, and explicit error returns via `std::expected`.
- Redpanda says its SQL port cut thread counts from roughly 20,000–23,000 to 35 per node at 64 clients in its benchmark setup, with the biggest improvements on cold scans. Warm ClickBench performance was roughly unchanged, and peak memory rose 20–30%. These are vendor-reported results.

## Source availability

Starting with version 26.3.1, new Redpanda Streaming and Operator releases are no longer source-available. The earlier R1 code remains on GitHub. Community Edition stays free up to 50 cores total per organization or legal entity across its clusters.

[Original announcement by Alexander Gallego](https://www.redpanda.com/blog/r2-the-engine-of-engines)
