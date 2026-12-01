# BioBenchHard evaluation methodology

BioBenchHard V1 evaluates complete model-and-harness configurations on 80 biology analysis tasks. Each task runs eight times per configuration, and refusals, timeouts, and errors count as failures. The leaderboard reports scores alongside average cost, token usage, and turns per run.

The evaluation design illustrates why harness and benchmark version matter when interpreting agent results. Repeated trials help characterize variability, and per-run resource metrics provide context for the aggregate score.

[Benchmark page](https://benchmarks.bio/biobenchhard#top)
