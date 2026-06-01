# Synthetic Crystallography Diffraction ML

This is a small proof-of-concept project I built to better understand how deep learning can be applied to crystallographic diffraction data. 

Coming from a background in Physics-Informed Neural Networks (PINNs) and computational physics, I was recently inspired by the *PhAI* approach (Larsen et al., 2024) to the crystallographic phase problem. I wanted to see if I could build a simple pipeline to train a Convolutional Neural Network (CNN) to recognize crystal symmetries purely from Fourier-transformed electron densities.

### What this notebook does:
1. **Mathematical Simulation:** Generates synthetic 2D electron density maps for three basic lattice types (Square, Hexagonal, Oblique).
2. **Diffraction:** Computes the 2D Fast Fourier Transform (FFT) to simulate reciprocal space (the diffraction pattern) and adds slight Poisson noise to mimic photon counting.
3. **Classification:** Trains a simple PyTorch/Keras CNN to classify the crystal symmetry directly from the noisy diffraction pattern.

*Note: Because this is a pristine mathematical toy dataset, the CNN achieves near 100% accuracy very quickly. The next logical step for this pipeline would be introducing realistic experimental noise, missing wedge artifacts, and scaling up to 3D space groups.*

Feel free to explore the notebook!
