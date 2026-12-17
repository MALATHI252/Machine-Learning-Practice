# Convolutional Neural Network (CNN) – MNIST Digit Classification

## Overview
This notebook focuses on implementing Convolutional Neural Networks (CNN) using Python and Keras to classify handwritten digits from the MNIST dataset.

## Dataset
- **Dataset:** MNIST Handwritten Digits Dataset
- Contains 28 × 28 grayscale images.
- 10 output classes (digits 0–9).
- Training and testing datasets are loaded using Keras.

## Topics Covered

### 1. Understanding CNN
- Convolution Layers
- Pooling Layers
- Fully Connected Layers

### 2. Dataset Loading and Visualization
- Loading the MNIST dataset using Keras.
- Exploring training and testing data.
- Visualizing handwritten digit images using Matplotlib.
- Checking corresponding digit labels.

### 3. Data Preparation
- Reshaping images into the required input dimensions (28 × 28 × 1).
- Converting image data into float32.
- Normalizing pixel values from 0–255 to 0–1.
- Converting output labels into categorical format using `to_categorical()`.

### 4. Building a Baseline CNN Model
Implemented a CNN using Keras Sequential API with:
- Conv2D layer (32 filters, 5 × 5 kernel).
- MaxPooling2D layer (2 × 2).
- Dropout layer (0.2).
- Flatten layer.
- Dense layer (128 neurons).
- Output layer (10 classes with Softmax activation).

### 5. Model Training and Evaluation
- Compiling the model using Adam optimizer.
- Using categorical cross-entropy loss.
- Training for 10 epochs.
- Batch size of 200.
- Evaluating model accuracy and loss on test data.

### 6. Image Prediction
- Loading an external image using PIL.
- Converting the image into grayscale.
- Resizing the image to 28 × 28 pixels.
- Converting the image into a NumPy array.
- Predicting the digit using the trained CNN model.
- Extracting the predicted class using `argmax()`.

### 7. Experimenting with a Larger CNN
Created a second CNN architecture by experimenting with:
- Multiple convolutional layers.
- Different filter sizes and feature maps.
- Multiple pooling layers.
- Dropout.
- Flatten and Dense layers.
- Model training and evaluation.

## Technologies and Libraries Used
- Python
- TensorFlow / Keras
- NumPy
- Matplotlib
- PIL (Pillow)
- Google Colab

## File Structure
- `25_11_2026.ipynb` – CNN implementation, model training, evaluation, image prediction and larger CNN experiment.

## Learning Objectives
- Understand the working of Convolutional Neural Networks.
- Learn image preprocessing techniques.
- Build and train CNN models using Keras.
- Understand model evaluation using accuracy and loss.
- Perform handwritten digit classification using deep learning.
- Experiment with different CNN architectures.
