# Chapter 03: Artificial Neural Networks

## Objectives
- Describe neuron models, activation functions, and architectures.
- Apply learning rules (Perceptron/Delta) and backpropagation for MLPs.
- Understand regularization and basic ANN applications.

## Theory

### Neuron Model & Activations
- Weighted sum z = w·x + b; activation φ(z): sigmoid, tanh, ReLU, leaky ReLU.
- Output/hidden layers choose appropriate activations; softmax for multi-class outputs.

### Architectures
- Perceptron (single layer): linear decision boundaries; limited to linearly separable problems.
- Multilayer Perceptron (MLP): hidden layers approximate nonlinear functions (Universal Approximation).
- Brief: CNNs (spatial features), RNNs (sequence modeling); mention only contextually.

### Learning Rules
- Hebbian: “cells that fire together wire together” (unsupervised concept).
- Perceptron/Delta rule: w ← w + η(y − ŷ)x for classification/regression.
- Backpropagation: compute gradients via chain rule; update weights with gradient descent; hyperparameters: learning rate, momentum, epochs, batch size.

### Losses & Regularization
- Loss: MSE (regression), cross-entropy (classification).
- Regularization: L2/L1, dropout, early stopping; prevents overfitting.

### Applications
- Pattern recognition, function approximation, forecasting, control.

## Key Terms
- Activation, Perceptron, Backpropagation, Loss, Regularization, Overfitting.

## Quick Revision
- Perceptron fails on non-separable data; MLP solves with hidden layers.
- Backprop = gradients via chain rule; tune learning rate.

## Exam Tips
- Provide a numeric delta-rule example for one data point.
- Outline backprop steps for a 2-layer MLP.

## Practice Questions
1. Train a perceptron on AND/OR and explain convergence.
2. Derive gradients for a single hidden-layer MLP with sigmoid activations.
