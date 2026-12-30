# Autoencoders and variational autoencoders

Megh Jesalpura · Day 2 lab

[Autoencoder primer](labs/autoencoders.pdf) · [Student notebook](labs/autoencoders.ipynb) · [Open in Colab](https://colab.research.google.com/github/prabhavpokharel/anais-2026-notes/blob/main/day-02/labs/autoencoders.ipynb)

Save a copy in Colab and run the setup cells in order. The Part 1 heading mentions Kaggle. The code clones [anais_vae](https://github.com/petehollandmj/anais_vae) from GitHub and extracts `archive.zip`. Check that the data loader reports **78,200 images and 46 classes** before training. If the Devanagari directory is missing, the initialization cell can fall back to MNIST digits.

## What makes a useful latent space?

Imagine describing a handwritten letter to a friend who must redraw it. You might say where the strokes start, how they curve and where they meet. In an autoencoder, the **encoder** creates a compact description and the **decoder** tries to redraw the image. The collection of possible descriptions is the **latent space**. A variational autoencoder (VAE) learns a distribution of possible descriptions for each image.

The notebook uses 32 × 32 grayscale Devanagari images. A deterministic autoencoder maps an image $x$ to a code $z$ and decodes it into a reconstruction. A narrow bottleneck forces the encoder to choose what information to retain. An overcomplete code can make copying easier. Compare reconstructions on held-out images to see whether the added capacity helps. (Primer, pp. 2–3)

Low reconstruction error alone gives little information about what the decoder will produce between the codes it has seen during training.

## How the VAE changes the experiment

The encoder estimates a distribution $q_\phi(z \mid x)$, typically a Gaussian with a learned mean and diagonal variance. The decoder models $p_\theta(x \mid z)$. To sample while keeping the computation differentiable, draw standard Gaussian noise and transform it. (pp. 4–8)

$$
z = \mu_\phi(x) + \sigma_\phi(x) \odot \epsilon, \qquad \epsilon \sim \mathcal{N}(0,I)
$$

The training objective, called the **evidence lower bound (ELBO)**, balances two goals. The reconstruction term rewards a code that helps explain the image. The second term encourages the encoder’s distribution to stay close to a reference distribution called the **prior**. The difference between distributions is measured using KL divergence. This makes it easier to sample new codes from the prior and decode them.

## Three comparisons for the notebook

- **Reconstruction.** Compare a standard autoencoder, an overcomplete autoencoder and a VAE on the same held-out characters. Look for missing or blurred strokes.
- **Generation.** Decode samples from the prior and interpolate between two encoded characters. Check whether intermediate images remain recognizable.
- **Classification.** Train a classifier on the latent code. Compare the encoder mean with sampled codes and use the same split when comparing with [the CNN lab](lab-crooked-scanner.md). The primer leaves the classifier design open (p. 9).

**Question.** Which character details can a reconstruction lose before a classifier starts confusing two classes?
