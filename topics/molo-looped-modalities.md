# MoLo: Mixture of Looped Modalities

MoLo gives text and image tokens separate recurrent cores and independently adjustable loop counts. Each pass can attend to the latest state of the other modality. One checkpoint can therefore allocate different amounts of inference compute to text and images without retraining.

On 10,000 CC12M prompts with one text loop, the authors report that increasing image loops from one to eight improved FID from 31.55 to 13.56. Eight loops exceeded the four used during training.

- [Original thread](https://x.com/mmderakhshani/status/2127743227507654694)
- [Related Mixture-of-Loops Transformer note](mixture-of-loops-transformer.md)
