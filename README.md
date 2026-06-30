# Handwritten Digit Generation using Generative Adversarial Networks (GANs)

A deep learning implementation of a Vanilla Generative Adversarial Network (GAN) using TensorFlow and Keras to generate realistic handwritten digits from the MNIST dataset through adversarial training.

---

## Overview

Generative Adversarial Networks (GANs) are a class of neural networks capable of learning complex data distributions to generate synthetic data. This project implements a Vanilla GAN consisting of a **Generator** and a **Discriminator** trained simultaneously in an adversarial setting. After training, the Generator learns to produce realistic handwritten digit images resembling those in the MNIST dataset.

---

## Key Features

- Implementation of a Vanilla GAN architecture
- Generator and Discriminator neural networks
- Adversarial training using TensorFlow and Keras
- Image generation from random latent vectors
- Visualization of generated handwritten digits
- Training on the MNIST handwritten digit dataset

---

## Dataset

The model is trained on the **MNIST** dataset containing:

- 60,000 training images
- 10,000 testing images
- 28 × 28 grayscale handwritten digit images
- 10 output classes (digits 0–9)

---

## Model Architecture

### Generator

- Input: 100-dimensional random noise vector
- Fully Connected Layers
- LeakyReLU Activation
- Output Layer producing a 28 × 28 generated image

### Discriminator

- Input: 28 × 28 image
- Fully Connected Layers
- LeakyReLU Activation
- Sigmoid Output Layer for binary classification (Real/Fake)

---

## Training Configuration

| Parameter | Value |
|-----------|------:|
| Epochs | 50 |
| Batch Size | 128 |
| Latent Dimension | 100 |
| Optimizer | Adam |
| Loss Function | Binary Cross Entropy |

---

## Tech Stack

- Python
- TensorFlow
- Keras
- NumPy
- Matplotlib
- Jupyter Notebook

---

## Repository Structure

```
GAN-MNIST-Handwritten-Digit-Generator
│
├── GAN_network.ipynb
├── README.md
├── requirements.txt
├── LICENSE
└── .gitignore
```

---

## Results

The Generator progressively learns the underlying distribution of handwritten digits during adversarial training and is capable of generating realistic synthetic images after convergence.

Example outputs and training visualizations can be found in the notebook.

---

## Future Improvements

- Deep Convolutional GAN (DCGAN)
- Conditional GAN (CGAN)
- Wasserstein GAN (WGAN-GP)
- Fashion-MNIST Support
- CIFAR-10 Dataset Support
- Interactive image generation interface

---

## Learning Outcomes

Through this project I gained practical experience with:

- Deep Learning
- Generative AI
- Neural Networks
- Adversarial Learning
- TensorFlow & Keras
- Model Training and Evaluation
