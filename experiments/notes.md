Experiments and Notes

This document records experiments, observations, issues, and learnings encountered during the development of the TensorFlow deep learning project. The focus is on understanding model behavior rather than maximizing accuracy.

1. Experiment Overview

Project Type: Supervised Image Classification
Dataset: Fashion-MNIST
Framework: TensorFlow and Keras

Objective:
To design, train, evaluate, and debug neural network models for multi-class image classification.

2. Experiment 1: Baseline Dense Neural Network

Model Description
Flatten layer
Fully connected dense layers
Softmax output layer

Observations
Training accuracy increased steadily.
Validation accuracy plateaued early.
Model struggled to generalize well on visually similar classes.

Issues Faced
Loss reduction was slower compared to CNN.
Model ignored spatial information.

Conclusion
Dense networks are limited for image-based tasks because they do not capture spatial features.

3. Experiment 2: Convolutional Neural Network (CNN)

Model Description
Convolution layers for feature extraction
MaxPooling layers for dimensionality reduction
Dense layers for classification

Observations
Faster convergence during training.
Better validation and test accuracy.
Improved recognition of shapes and edges.

Issues Faced
Slight confusion between visually similar clothing items.
Sensitive to image quality during custom image testing.

Conclusion
CNNs perform significantly better than dense models for image classification tasks.

4. Training Behavior Analysis

Accuracy Trends
Training accuracy increased consistently.
Validation accuracy closely followed training accuracy.
No severe overfitting observed within limited epochs.

Loss Trends
Training loss decreased smoothly.
Validation loss stabilized after initial epochs.

5. Evaluation and Error Analysis

Common Misclassifications
Shirt and T-shirt top
Pullover and Coat

Reason for Errors
Similar texture and shape between classes.
Low image resolution of 28 by 28 pixels.

Visual Inspection
Misclassified images were often ambiguous even to human observers.

6. Custom Image Testing Notes

Observations
Model performed well on clean grayscale images.
Performance dropped on real-world images with background noise.

Reason
Training data was clean and centered.
Real images differ in lighting, orientation, and background.

7. Debugging and Internals

Issues Encountered
Input shape mismatches during early experiments.
Model saving and loading issues due to Keras 3 format changes.

Fixes Applied
Explicit input shape definition.
Saving models using the .keras format.

8. Key Learnings

Importance of data preprocessing and normalization.
CNNs are better suited for image tasks than dense networks.
Monitoring validation metrics is critical for detecting overfitting.
Understanding TensorFlow internals helps debug training issues.

9. Limitations

Limited dataset resolution.
No data augmentation used.
Simple CNN architecture.

10. Future Improvements

Apply data augmentation techniques.
Train deeper CNN architectures.
Use learning rate schedulers.
Test on real-world fashion datasets.

11. Final Remarks

This project provided a complete understanding of the deep learning workflow using TensorFlow, from data preprocessing to model debugging and evaluation.