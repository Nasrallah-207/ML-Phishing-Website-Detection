
# Adversarial Robustness Evaluation of CNNs Using FGSM

## Overview

This project investigates the vulnerability of a
Convolutional Neural Network (CNN) to adversarial
examples generated using the Fast Gradient Sign Method
(FGSM).

The experiment uses MNIST handwritten digit images.

## Dataset

- Dataset: MNIST
- Training images: 60,000
- Testing images: 10,000
- Image dimensions: 28 x 28
- Classes: 10 (digits 0-9)

## CNN Architecture

- Convolutional layer 1: 32 filters
- Convolutional layer 2: 64 filters
- Max pooling
- Fully connected layer: 128 neurons
- Output layer: 10 classes
- Optimizer: Adam
- Training epochs: 2

## Baseline Performance

Test accuracy on clean images: 98.55%

## Adversarial Attack

Fast Gradient Sign Method (FGSM).

The experiment evaluates five perturbation strengths:

| Epsilon | Adversarial Accuracy | Attack Success Rate |
|---|---:|---:|
| 0.00 | 98.55% | 0.00% |
| 0.05 | 95.06% | 3.54% |
| 0.10 | 87.78% | 10.93% |
| 0.20 | 52.16% | 47.07% |
| 0.30 | 10.05% | 89.80% |

Attack success rate is calculated among images
correctly classified before the attack.

## Visualizations

### Robustness Curve

![FGSM Robustness](fgsm_robustness.png)

### Adversarial Examples

![FGSM Examples](fgsm_examples.png)

## Technologies

- Python
- PyTorch
- Torchvision
- NumPy
- Pandas
- Matplotlib
- Google Colab

## Methodology

1. Download and prepare MNIST.
2. Train a CNN classifier.
3. Evaluate clean test accuracy.
4. Implement untargeted white-box FGSM.
5. Generate adversarial examples at different epsilon values.
6. Measure adversarial accuracy and attack success rate.
7. Visualize image perturbations and robustness results.

## Limitations

- Experiments are restricted to MNIST.
- Only one CNN architecture was evaluated.
- FGSM is a white-box, single-step attack.
- Results do not establish robustness against other
  attack methods or real-world image systems.

## Future Work

- Evaluate additional adversarial attack methods.
- Investigate adversarial training.
- Compare different CNN architectures.
- Evaluate defensive techniques.

## Development

Independent undergraduate technical project
developed with AI-assisted coding and debugging.
