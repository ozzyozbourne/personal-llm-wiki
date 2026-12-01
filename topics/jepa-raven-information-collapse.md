# JEPA information collapse on RAVEN

Marc Schmidt reports over 90% accuracy on unsupervised RAVEN with his JEPA architecture after about 20 GPU-minutes. He identifies the In-Out 2×2 subset as a remaining weakness. The post supplies no paper or reproduction code, so the result and its state-of-the-art claim remain unverified.

Schmidt distinguishes representation collapse from loss of task-relevant information. An encoder can produce varied representations overall while squeezing small visual details into low-variance features. A useful follow-up would be to compare aggregate accuracy and per-subset results under the same evaluation protocol, then probe whether the representation preserves the small details those puzzles require.

- [Schmidt’s post and quoted discussion](https://x.com/MarcJSchmidt/status/2127794415968104690)
- [Related architecture experiments on V-JEPA](supermimic-speedrun.md)
