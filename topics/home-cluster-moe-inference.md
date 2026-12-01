# Home-cluster inference for a 180B MoE

Stan Hawkin reports running a sparse 180B model with about 6B active parameters per token on a Turing Pi 2.5 board with three 32 GB RK1 modules and a 16 GB Jetson Orin NX (112 GB total across four nodes). Reported generation was 11 tokens/s on prose and code and up to 18.9 tokens/s for code edits, with a 128K context window.

The author reports about 5 tokens/s with layer splitting in llama.cpp. Custom MoE tensor parallelism keeps the three RK1 nodes working concurrently. Weights stay on the nodes and the 1 Gbps interconnect carries activations. The quoted speeds are specific to the author's workloads and setup.

- [Original thread](https://x.com/078sky/status/2127489130561163559)
- [Related MoE load balancing note](mega-moe-load-balancing.md)
