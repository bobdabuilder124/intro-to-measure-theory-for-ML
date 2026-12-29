# A Friendly Introduction to Mathematical Machine Learning Research

**Brandon Yea · 2024 · Expository research paper**

*Measure Theory · Functional Analysis · Neural Networks · Generative Models · Optimal Transport*

[**Read the full paper (PDF)**](./paper.pdf)

## Overview

Why can neural networks approximate complex functions, and how can generative models learn to reproduce a probability distribution?

This 24-page paper explores the mathematical foundations behind these two questions. It connects measure theory and functional analysis to foundational results in neural network approximation and generative adversarial networks (GANs), presenting the underlying definitions, proofs, and mathematical derivations in a unified exposition.

## Research Highlights

### 1. Universal Approximation of Neural Networks

Examines foundational results by Cybenko and Hornik and explains how neural network representations can approximate continuous and measurable functions under appropriate assumptions.

The paper studies finite sums of the form

```math
G(x) = \sum_{j=1}^{N} \alpha_j\,\sigma(w_j^\top x + \theta_j).
```

The discussion connects approximation guarantees to density in function spaces, the Hahn–Banach theorem, the Riesz representation theorem, and the Stone–Weierstrass theorem.

### 2. Mathematical Foundations of Generative Adversarial Networks

Develops a measure-theoretic perspective on generative modeling by representing the distribution produced by a generator as a push-forward measure:

```math
\mu = G_{\#}\xi.
```

This perspective provides a common framework for studying how a generator transforms a latent probability distribution into a distribution over the data space.

### 3. From Probability Measures to GAN Objectives

Examines two approaches to comparing real and generated distributions:

| Framework | Mathematical foundations | Focus |
| --- | --- | --- |
| **f-GAN** | Absolute continuity, Radon–Nikodym derivatives, convex conjugates | Variational divergence minimization |
| **Wasserstein GAN (WGAN)** | Optimal transport, Wasserstein-1 distance, Kantorovich duality | Distribution matching using a 1-Lipschitz critic |

The paper works through how these mathematical frameworks lead to adversarial optimization objectives.

## Paper Outline

| Section | Topic | Pages |
| --- | --- | --- |
| 1–2 | Introduction and machine learning background | 1–2 |
| 3 | Neural network approximation and mathematical preliminaries | 2–14 |
| 4 | Generative networks, f-divergence, and optimal transport | 14–22 |
| 5 | Conclusion | 22 |

## Selected Literature

- Cybenko (1989), *Approximation by Superpositions of a Sigmoidal Function*.
- Hornik et al. (1989), *Multilayer Feedforward Networks Are Universal Approximators*.
- Goodfellow et al. (2014), *Generative Adversarial Nets*.
- Nowozin et al. (2016), *f-GAN: Training Generative Neural Samplers Using Variational Divergence Minimization*.
- Arjovsky et al. (2017), *Wasserstein GAN*.

The full bibliography is included in the paper.

## Citation

If you reference this exposition, please cite:

```bibtex
@unpublished{yea2024mathematicalml,
  author = {Yea, Brandon},
  title  = {A Friendly Introduction to Mathematical Machine Learning Research},
  year   = {2024},
  note   = {Expository manuscript}
}
```

## About This Repository

This repository hosts the research manuscript rather than a software implementation. The available version is a draft and focuses on explaining and connecting established mathematical results, not introducing a new model architecture or reporting empirical benchmarks.
