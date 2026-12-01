# NVIDIA and Cerebras disaggregated inference

The announced design pairs NVIDIA GB300 NVL72 for prefill (prompt processing) with Cerebras CS-3 for decode (token generation). NVIDIA Dynamo coordinates the stages, and the interconnect transfers the KV cache between them. The stages can scale independently. A practical question is how transfer overhead affects time to first token and throughput at different context lengths.

- [NVIDIA announcement](https://nvidianews.nvidia.com/news/cerebras-and-nvidia-collaborate-to-accelerate-agentic-inference)
- [Original X post](https://x.com/zhennydez/status/2127806724572860899)
