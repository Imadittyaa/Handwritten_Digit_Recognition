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

<img width="556" height="413" alt="image" src="https://github.com/user-attachments/assets/94dc4d9d-2fd4-4898-9541-9e416cb69684" />

<img width="556" height="413" alt="image" src="https://github.com/user-attachments/assets/847aea44-ed75-44a6-a1c3-1038f738f7b2" />


### CNN Training Performance

Add your CNN accuracy and loss plots here.

<img width="556" height="413" alt="image" src="https://github.com/user-attachments/assets/f7dc585b-a235-4096-a2a3-ccce35e89a94" />
<img width="565" height="413" alt="image" src="https://github.com/user-attachments/assets/f346a18a-da7e-4648-bddc-00a6c7cbf82d" />


## Misclassified Images

The project also visualizes 5 incorrectly classified test images to understand where the model struggles.

<img width="390" height="125" alt="image" src="https://github.com/user-attachments/assets/b0b58e14-63fa-47e5-ae3f-2a4064abe5a9" />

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
