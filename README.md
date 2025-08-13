# Cats vs Dogs Classification with InceptionV3

## Overview
This project demonstrates Transfer Learning with the InceptionV3 convolutional neural network to classify images of cats and dogs.

## Steps
1. **Load Pre-trained Model**
   - Input shape: (150, 150, 3)
   - include_top=False to remove the original dense layers
   - Freeze all convolutional layers

2. **Select Intermediate Layer**
   - Choose 'mixed7' as the last feature extraction layer

3. **Add Custom Classifier Head**
   - Flatten layer
   - Dense (1024 units, ReLU)
   - Dropout (0.2)
   - Dense (1 unit, sigmoid) for binary classification

4. **Prepare Dataset**
   - Download Cats & Dogs dataset from TensorFlow
   - Organize into training and validation sets
   - Use image_dataset_from_directory with image_size=(150,150)

5. **Train the Model**
   - Loss: binary_crossentropy
   - Optimizer: Adam
   - Metric: accuracy
   - Train only top layers initially

6. **Evaluate & Improve**
   - Validate model performance
   - Optionally fine-tune deeper layers

## Technologies
- TensorFlow / Keras
- InceptionV3
- Python
- Jupyter Notebook
