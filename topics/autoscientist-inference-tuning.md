# AutoScientist for inference tuning

Adaption and Cloudflare tested AutoScientist as a way to tune inference server settings on existing GPUs. Adaption reports 33–73% faster per-user token generation across four open-weight models versus default settings, and up to 9% improvement over expert configurations.

In its tuning comparison, Adaption says AutoScientist met all speed and latency targets in two attempts, Codex took ten, and OpenCode did not reach the target. These are vendor-reported results for the tested setup. Per-user generation speed is distinct from aggregate server throughput. A useful follow-up is whether the gains hold across other concurrency levels and prompt lengths.

[Announcement and research link](https://x.com/adaption_ai/status/2127825217800261950)
