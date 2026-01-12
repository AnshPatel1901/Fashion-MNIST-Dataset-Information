End-to-End Deep Learning Project Using TensorFlow

Dataset Description and Source

The Fashion-MNIST dataset is used in this project. It is a publicly available dataset consisting of 70,000 grayscale images of fashion products categorized into 10 different classes. Each image has a resolution of 28 by 28 pixels.

The dataset is divided into 60,000 training samples and 10,000 test samples. The classes include T-shirt or top, Trouser, Pullover, Dress, Coat, Sandal, Shirt, Sneaker, Bag, and Ankle boot.

Source of the dataset is the Fashion-MNIST repository provided by Zalando and available through TensorFlow datasets.

Problem Definition

The goal of this project is to build a supervised deep learning model capable of classifying grayscale images of clothing items into one of ten predefined categories. The focus of the project is on understanding the complete deep learning workflow using TensorFlow, including data preprocessing, model design, training, evaluation, and debugging, rather than achieving state-of-the-art accuracy.

Model Architectures Tried

Two different neural network architectures were implemented and analyzed.

The first model is a baseline fully connected neural network. It consists of a flatten layer followed by dense layers with ReLU activation and a softmax output layer. This model was used to understand the limitations of dense layers for image-based tasks.

The second model is a convolutional neural network. It includes convolution layers for feature extraction, max pooling layers for dimensionality reduction, and dense layers for classification. This architecture was better suited for capturing spatial features in image data.

Training Strategy

The models were trained using sparse categorical crossentropy as the loss function and the Adam optimizer with a learning rate of 0.001. Training was performed using mini-batches with a batch size of 64 for a fixed number of epochs.

The dataset was normalized before training, and a separate validation set was created from the training data to monitor model performance and detect overfitting. TensorFlow data pipelines were used to improve training efficiency.

Key Learnings

This project provided hands-on experience with TensorFlow tensors and eager execution. It demonstrated the importance of data preprocessing and normalization for stable training. The comparison between dense and convolutional models highlighted the importance of spatial feature extraction for image classification tasks.

The project also helped in understanding training behavior through loss and accuracy curves, performing error analysis, and exploring TensorFlow internals such as gradients, parameters, callbacks, and model persistence.

Limitations and Future Improvements

The project was limited by the low resolution of the Fashion-MNIST images and the use of a simple CNN architecture. Data augmentation was not applied, and training was performed for a limited number of epochs.

Future improvements include applying data augmentation techniques, training deeper convolutional models, using learning rate schedulers, adding regularization methods such as dropout and batch normalization, and extending the project to real-world fashion image datasets.

Project Status

The project is complete and successfully demonstrates an end-to-end deep learning workflow using TensorFlow and Keras.