# Evaluating agent traces

Jayesh compares trace review methods using 5,328 BenchChat runs and 128 frozen traces. Removing archive overhead reduced one trace from nearly 34 million tokens to 244,348 while retaining messages and captured tool inputs and results.

Measure cleaned traces first. When questions require evidence from across a run, a single chronological read can answer several questions together. Use relevant record types or deterministic checks when the signal is narrower. The full-trace reference judge agreed with itself 97.2% of the time on a repeated subset, so agreement scores have a noisy reference.

- [Original guide](https://x.com/wjayesh/status/2127801451254845826)
- [Related skill evaluation note](evaluating-agent-skills.md)
