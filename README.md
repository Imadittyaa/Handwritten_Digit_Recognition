# Handwritten_Digit_Recognition
MNIST Handwritten Digit Classification using Artificial Neural Networks (ANN) and Convolutional Neural Networks (CNN). This project explores model training, performance evaluation, overfitting analysis, and comparison of both architectures using TensorFlow and Keras.

A Deep Learning project focused on classifying handwritten digits (0–9) from the MNIST dataset using **Artificial Neural Networks (ANN)** and **Convolutional Neural Networks (CNN)**.

The project explores model architecture, training performance, overfitting, and prediction errors while comparing both models.

## Dataset

- **Dataset:** MNIST Handwritten Digits
- **Source:** TensorFlow Keras Datasets
- **Training Samples:** 60,000
- **Testing Samples:** 10,000
- **Image Size:** 28 × 28 pixels
- **Classes:** 10 (Digits 0–9)

## Project Workflow

1. Load the MNIST dataset using `tf.keras.datasets.mnist`.
2. Normalize pixel values to the range 0–1.
3. Visualize 10 sample images with their labels.
4. Build and train a simple ANN model.
5. Plot training and validation accuracy and loss.
6. Analyze overfitting during training.
7. Build and train a CNN model using Conv2D and MaxPooling2D layers.
8. Compare ANN and CNN test accuracy.
9. Visualize 5 incorrectly classified test images with their actual and predicted labels.

## Models

### 1. Artificial Neural Network (ANN)

**Architecture:**
- Flatten
- Dense (128 neurons, ReLU)
- Dense (10 neurons, Softmax)

**Training Configuration:**
- Epochs: 5
- Validation Split: Used during training
- Loss Function: Sparse Categorical Crossentropy

### 2. Convolutional Neural Network (CNN)

**Architecture:**
- Conv2D
- MaxPooling2D
- Conv2D
- MaxPooling2D
- Classification layers

The CNN extracts spatial features from handwritten digit images using convolution and pooling operations.

## Model Performance Comparison

| Model | Test Accuracy |
|---|---|
| ANN | Add your result |
| CNN | Add your result |

*Replace the placeholders with your actual test accuracy.*

## Training Visualizations

### ANN Training Performance

Add your ANN accuracy and loss plots here.

<img width="576" height="455" alt="image" src="https://github.com/user-attachments/assets/dd1c9776-f33e-4f86-a770-4c3c1269f118" />
<img width="576" height="455" alt="image" src="https://github.com/user-attachments/assets/94a6c447-9d0f-4a91-8e38-bec88b66570f" />

### CNN Training Performance

Add your CNN accuracy and loss plots here.

<img width="576" height="455" alt="image" src="https://github.com/user-attachments/assets/f229854d-e26d-42b5-9eb2-df7a1fdd3ee2" />
<img width="584" height="455" alt="image" src="https://github.com/user-attachments/assets/857fea39-b0df-4739-9688-6c801840dbe1" />

## Misclassified Images

The project also visualizes 5 incorrectly classified test images to understand where the model struggles.

<img width="390" height="125" alt="image" src="https://github.com/user-attachments/assets/b0b58e14-63fa-47e5-ae3f-2a4064abe5a9" />

## ANN vs CNN

ANN Validation Accuracy: 97.20%
CNN Validation Accuracy: 99.11%
Difference: 1.91% (CNN improvement)
<img width="540" height="374" alt="image" src="https://github.com/user-attachments/assets/2709fa2d-7998-40f0-a1f6-3888bd563f51" />

## Technologies Used

- Python
- TensorFlow & Keras
- NumPy
- Matplotlib
- Google Colab

## Key Learnings

- Understanding ANN and CNN architectures.
- Image normalization and preprocessing.
- Training and validation performance analysis.
- Identifying overfitting.
- Comparing neural network architectures.
- Analyzing incorrect model predictions.

## Author

**Aditya**

GitHub: https://github.com/Imadittya/
