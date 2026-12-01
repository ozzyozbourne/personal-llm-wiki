# Understanding Diffusion Models

Calvin Luo’s tutorial connects the variational and score-based views of diffusion. It starts with the evidence lower bound (ELBO) and hierarchical variational autoencoders, then shows how a fixed forward process adds noise and a learned reverse process removes it.

The tutorial connects three ways of describing reverse denoising: estimating the clean sample, predicting the added noise, and estimating the score (the gradient of the log density). It also explains classifier guidance and classifier-free guidance.

This is background for [RADS](rads-diffusion-memorization.md), which steers the denoising trajectory at sampling time to reduce memorization.

- [Tutorial](https://calvinyluo.com/2022/08/26/diffusion-tutorial.html)
- [Equation 2 bookmark](https://calvinyluo.com/2022/08/26/diffusion-tutorial.html#mjx-eqn%3Aeq%3A2)
- [Printable version](https://arxiv.org/abs/2208.11970)
