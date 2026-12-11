# Skin Cancer Detection using TensorFlow

## About the Project

This project focuses on developing a deep learning-based image classification system to distinguish between **benign and malignant skin lesions** using skin image data.

The project uses Python and TensorFlow to explore image preprocessing, dataset preparation, and deep learning techniques for binary classification.

## Objectives

- Classify skin lesion images into benign and malignant categories.
- Perform image preprocessing and normalization.
- Develop and train a deep learning classification model.
- Evaluate model performance using validation metrics.
- Explore transfer learning techniques using EfficientNetB7.

## Technologies Used

- Python
- TensorFlow
- Keras
- NumPy
- Pandas
- Matplotlib
- Seaborn
- Scikit-learn
- PIL (Python Imaging Library)

## Project Workflow

1. **Data Collection:** Load skin lesion images from the dataset.
2. **Data Preprocessing:** Resize images to 224 × 224 pixels and normalize pixel values.
3. **Data Labelling:** Assign binary labels to benign and malignant images.
4. **Dataset Splitting:** Divide the dataset into training (85%) and validation (15%) sets.
5. **Model Development:** Build a neural network using TensorFlow and Keras.
6. **Model Training:** Train the model using the prepared image datasets.
7. **Evaluation:** Analyse training and validation loss and AUC scores.

## Dataset

The current dataset contains 270 images organized into two categories:

- **Benign**
- **Malignant**

The dataset is organized into separate folders for each class.

## Model Development

The project uses TensorFlow and Keras to develop a binary image classification model.

The current implementation includes:
- Image preprocessing and resizing.
- Neural network architecture with Dense layers.
- Batch Normalization and Dropout.
- Adam optimizer.
- Binary classification using a sigmoid output layer.
- AUC as an evaluation metric.

EfficientNetB7 has also been explored as a potential transfer learning architecture.

## Current Status

The initial implementation includes image preprocessing, dataset preparation, model development, and initial training for 5 epochs.

Further improvements to model architecture, training configuration, and evaluation are ongoing.

## Future Improvements

- Integrate EfficientNetB7 into the classification architecture.
- Improve model performance through hyperparameter tuning.
- Apply data augmentation techniques.
- Evaluate using precision, recall, F1-score, and confusion matrix.
- Develop a simple interface for image-based predictions.

## Disclaimer

This project is developed for educational and research purposes only. It is not intended for medical diagnosis or to replace professional medical advice.

## Authors

**Sevitha Yarramasu**

---

If you find this project interesting, feel free to explore the repository!
