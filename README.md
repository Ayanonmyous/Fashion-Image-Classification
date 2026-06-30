# Fashion Image Classification using CNN

A TensorFlow/Keras implementation of a Convolutional Neural Network (CNN) for classifying clothing images from the **Fashion-MNIST** dataset. The project covers the complete deep learning pipeline, from data preprocessing and augmentation to model evaluation and feature map visualization.

## Highlights

- Custom CNN architecture with Batch Normalization and Dropout
- Image augmentation using `ImageDataGenerator`
- Feature map visualization for model interpretability
- Performance evaluation using confusion matrix and classification report
- Softmax-based prediction probabilities

## Tech Stack

**Python • TensorFlow • Keras • NumPy • Matplotlib • OpenCV • Pillow • Scikit-learn**

## Results

| Metric | Score |
|--------|------:|
| Test Accuracy | **89.73%** |
| Test Loss | **0.2903** |
| Weighted F1-Score | **0.90** |

**Observations**

- Achieved nearly **90%** test accuracy after 10 training epochs.
- Strong performance on classes such as **Trouser**, **Bag**, **Sandal**, and **Ankle Boot**.
- Most misclassifications occurred between visually similar upper-body garments such as **Shirt**, **Coat**, and **Pullover**.

## Visualizations

- Training & Validation Accuracy/Loss
- Sample Predictions
- Confusion Matrix
- CNN Feature Maps

## Acknowledgements

This implementation was developed for learning purposes and was inspired by the work of **Kalashi-Saed-Collaborations** on the **MCNN-14 Fashion Image Classification** project.

Repository:  
https://github.com/Kalashi-Saed-Collaborations/MCNN-14-Fashion-Image-Classification
