# Handwritten Digit Recognition with CNN (MNIST)

A Deep Learning project that classifies handwritten digits (0-9) using the MNIST dataset. Built a Convolutional Neural Network (CNN) with **TensorFlow** and **Keras**.

> This is one of my old projects that I stumbled upon when I was cleaning for space. Thought it would be better if I upload it here.


## Project Overview
The goal of this project is to build a classifier for the MNIST dataset which consists of 60,000 training images and 10,000 testing images of handwritten digits. The model handles image preprocessing, feature extraction via convolution layers, and classification via dense layers.


## Technologies Used
* Python 3.x
* TensorFlow / Keras
* NumPy & Pandas
* Matplotlib & Seaborn

## Model Architecture
The model uses a Sequential CNN architecture designed to capture both broad shapes (edges/curves) and fine details:

1.  **Input Layer:** 28x28 Grayscale images.
2.  **Conv2D Block 1:**
    * 2x Convolutional Layers (32 filters, 5x5 kernel, ReLU activation).
    * Captures high-level features like edges.
    * **MaxPool2D:** Reduces dimensionality.
    * **Dropout (0.25):** Prevents overfitting.
3.  **Conv2D Block 2:**
    * 2x Convolutional Layers (64 filters, 3x3 kernel, ReLU activation).
    * Captures complex patterns and details.
    * **MaxPool2D:** Further downsampling.
    * **Dropout (0.25):** Regularization.
4.  **Classification Head:**
    * **Flatten:** Converts 2D maps to 1D vector.
    * **Dense (128 units):** Fully connected layer with ReLU.
    * **Dropout (0.5):** Heavy regularization before final guess.
    * **Output Layer (10 units):** Softmax activation for probability distribution (0-9).

## Results
| Metric | Score |
| :--- | :--- |
| **Validation Accuracy** | 99.28% |
| **Validation Loss** | 0.0307 |
| **Test Accuracy** | **99.31%** |
| **Test Loss** | 0.0206 |

## Confusion Matrix

<img width="778" height="659" alt="confusion_matrix" src="https://github.com/user-attachments/assets/713ffb4c-24ae-4514-b02e-6c80d2ba24d3" />
*(Above: Confusion Matrix showing model predictions vs true labels)*

## Resources

```bash
https://www.kaggle.com/code/amyjang/tensorflow-mnist-cnn-tutorial#2.4-Label-Encoding
```
