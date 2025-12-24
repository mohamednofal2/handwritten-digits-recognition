# Handwritten Digits Recognition

A Machine Learning project that classifies handwritten digits (0-9) using the MNIST dataset and a Deep Learning approach with TensorFlow/Keras.

## Project Overview
The model is built using a Sequential Artificial Neural Network (ANN) that processes 28x28 pixel images. It flattens the input and uses multiple dense layers with Dropout to prevent overfitting, achieving high accuracy on the test set.

## Dataset
The project uses the **MNIST dataset**, which consists of 70,000 grayscale images of handwritten digits. 
- **Training set**: 60,000 images
- **Test set**: 10,000 images

## Model Architecture
1. **Flatten Layer**: Converts 2D 28x28 images into a 1D vector of 784 pixels.
2. **Dense Layer (128 units)**: ReLU activation.
3. **Dense Layer (32 units)**: ReLU activation.
4. **Output Layer (10 units)**: Softmax activation for multi-class classification.

## Performance
- **Accuracy**: The model achieves significant accuracy on the MNIST test suite.
- **Visualization**: Includes a confusion matrix and loss/accuracy plots to evaluate performance.

## How to Run
1. Clone the repository.
2. Install dependencies: `pip install -r requirements.txt`
3. Open `handwritten-digits-recognition.ipynb` in Jupyter Notebook or Google Colab and run all cells.