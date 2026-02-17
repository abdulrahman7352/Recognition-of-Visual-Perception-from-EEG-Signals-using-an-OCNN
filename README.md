# 🧠 EEG Visual Perception Decoding using Oscillatory CNN (OCNN)

This repository contains the implementation of an Oscillatory Convolutional Neural Network (OCNN) framework for decoding and reconstructing visual perception from EEG signals. The project combines biologically inspired neural modeling with deep learning to understand how brain rhythms encode visual information.

This work was accepted at the **17th International Conference on Intelligent Human-Computer Interaction (IHCI-2025), Springer LNCS**.

---

## 📌 Overview

Understanding how neural signals represent perception is a key challenge in brain-computer interfaces (BCI) and computational neuroscience. Traditional models classify EEG signals but cannot reconstruct what a person actually sees or imagines.

This project addresses that gap by:

- Extracting spatiotemporal features from EEG signals
- Learning oscillatory neural representations
- Reconstructing visual stimuli from brain activity

We propose a two-stage pipeline:

1. **Feature Extraction:** Oscillatory CNN (OCNN) learns rhythmic EEG patterns
2. **Reconstruction:** Conditional GAN (cGAN) generates visual images from learned features

The model demonstrates how oscillatory neural dynamics can encode and reconstruct visual perception.

---

## 🧪 Key Results

- **93.18% accuracy** on imagined character classification from EEG
- **89.03% accuracy** on object image classification
- **94.03% validation accuracy** for reconstructed images
- Outperformed existing EEG decoding approaches
- Achieved strong SSIM scores for visual reconstruction

The OCNN model uses **Hopf oscillatory neurons**, enabling better representation of rhythmic brain activity compared to standard CNN/RNN approaches.

---

## 🏗️ Methodology

### 1. EEG Preprocessing
- Dataset: ThoughtViz EEG dataset
- 14-channel EEG recordings (10–20 system)
- Bandpass filtering and normalization
- Topographic mapping to spatial frames

EEG signals were transformed into spatial-temporal topographic images to preserve electrode relationships and temporal dynamics.

### 2. Oscillatory CNN (OCNN)
- CNN layers combined with Hopf oscillators
- Captures phase, frequency, and amplitude information
- Learns biologically meaningful oscillatory patterns

Oscillatory layers model rhythmic neural activity more realistically than traditional neural networks.

### 3. Conditional GAN Reconstruction
- OCNN features → generator input
- Generates visual stimulus images
- Discriminator validates realism

This enables reconstruction of imagined visual characters from EEG signals.

---

## ⚙️ Tech Stack

**Languages & Libraries**
- Python
- PyTorch / TensorFlow
- NumPy
- SciPy
- Matplotlib

**Concepts Used**
- Deep Learning
- Signal Processing
- GANs
- Oscillatory Neural Networks
- Brain-Computer Interfaces

---

## 📊 Applications

- Brain-Computer Interfaces (BCI)
- Neural decoding & reconstruction
- Cognitive neuroscience research
- Assistive communication systems
- Interpretable AI for neural data

---

## 🚧 Current Limitations

- Works best on simple grayscale characters
- Requires subject-specific training
- Limited generalization across fonts/images
- Needs multimodal data (EEG + fMRI) for scaling

Future work will integrate attention mechanisms and multimodal neural data to improve generalization.
