# Deep Learning Experiments: Denoising Autoencoder & Variational Autoencoder

## Overview
This project contains two deep learning experiments focused on **unsupervised representation learning** using Autoencoders:

- **Exp 6A:** Denoising Autoencoder (DAE) — learns to reconstruct clean data from noisy input  
- **Exp 6B:** Variational Autoencoder (VAE) — learns probabilistic latent representations for data generation  

These models are widely used in **noise reduction, feature learning, and generative modeling**.

---

## Objectives
- Understand Autoencoder-based architectures
- Learn how models encode and reconstruct data
- Apply noise robustness using DAE
- Explore probabilistic generative modeling using VAE
- Compare reconstruction and generation capabilities

---

## Experiment Details

### Exp 6A — Denoising Autoencoder (DAE)

#### Concept
A Denoising Autoencoder learns to reconstruct the **original clean input** from a **corrupted/noisy version**.

#### Workflow
1. Add noise to input data
2. Encoder compresses noisy input → latent representation
3. Decoder reconstructs clean output
4. Model learns noise-robust features

#### Architecture
- Encoder:
  - Dense / Conv layers
- Latent representation (compressed features)
- Decoder:
  - Reconstruct original input

#### Key Idea
Instead of learning identity mapping, the model learns **noise removal**.

---

### Exp 6B — Variational Autoencoder (VAE)

#### Concept
A Variational Autoencoder learns a **probability distribution** over latent space, enabling **data generation**.

#### Workflow
1. Input encoded into:
   - Mean (μ)
   - Variance (σ²)
2. Sample latent vector using reparameterization trick
3. Decoder reconstructs input
4. Loss combines:
   - Reconstruction Loss
   - KL Divergence

#### Architecture
- Encoder → outputs μ and σ
- Latent sampling (reparameterization trick)
- Decoder → reconstructs input

#### Key Idea
VAE enables:
- Smooth latent space
- New data generation
- Better generalization

---

## Results

### DAE
- Successfully removes noise from input data
- Learns robust feature representations

### VAE
- Generates meaningful reconstructions
- Captures data distribution
- Enables sampling from latent space

---

## Technologies Used
- Python
- NumPy, Pandas
- TensorFlow / Keras (or PyTorch)
- Matplotlib

---

## Author
Anurag Yadav
