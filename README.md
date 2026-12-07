# Workshop Projects – Deep Learning

This repository contains three deep learning projects implemented using Python, TensorFlow/Keras, and Google Colab as part of a technical workshop. These projects demonstrate different deep learning approaches, including Artificial Neural Networks (ANN), Convolutional Neural Networks (CNN), and Transformer-based models.

---

## 1. Artificial Neural Network (ANN) Implementation

### Project Description

An Artificial Neural Network (ANN) is a deep learning model inspired by the structure of the human brain. It consists of interconnected neurons organized into input, hidden, and output layers. The network learns patterns from training data by adjusting weights and biases.

### Technologies Used

- Python
- TensorFlow / Keras
- NumPy
- Pandas
- Matplotlib
- Google Colab

### Implementation Steps

1. Import the required Python libraries.
2. Load the dataset and examine its structure.
3. Preprocess the data by handling missing values and encoding categorical variables, if required.
4. Split the dataset into training and testing sets.
5. Normalize or scale the input features, if required.
6. Build the ANN model using input, hidden, and output layers.
7. Compile the model using an appropriate optimizer, loss function, and evaluation metric.
8. Train the model using the training dataset.
9. Evaluate the trained model using testing data.
10. Visualize the training performance and analyze the predictions.

### Expected Outcome

The ANN learns patterns from the training data and uses them to make predictions on unseen data. Its performance can be evaluated using suitable metrics based on the task.

---

## 2. Dog and Cat Image Classification Using CNN

### Project Description

This project uses a Convolutional Neural Network (CNN) to classify images into two categories: dogs and cats. CNNs are deep learning models designed to automatically extract visual features such as edges, shapes, textures, and patterns from images.

### Technologies Used

- Python
- TensorFlow / Keras
- NumPy
- Matplotlib
- Google Colab
- Convolutional Neural Network (CNN)

### Implementation Steps

1. Import the required libraries.
2. Load the dog-and-cat image dataset.
3. Preprocess the images by resizing them to a fixed dimension and normalizing pixel values.
4. Divide the dataset into training and validation sets.
5. Construct a CNN using three convolutional layers.
6. Apply activation functions and pooling layers to extract important image features.
7. Flatten the extracted features and pass them through fully connected layers.
8. Add a suitable output layer for binary classification.
9. Compile the model using an appropriate optimizer and loss function.
10. Train the model using the training images.
11. Evaluate the model using validation data.
12. Test the trained model on sample images and display the predicted class.

### Expected Outcome

The trained CNN predicts whether an input image contains a dog or a cat. Model performance can be analyzed using accuracy, loss curves, and predictions on sample images.

---

## 3. Transformer-Based Next-Token Prediction Using Basic Self-Attention

### Project Description

This project focuses on developing a Transformer-based language model that predicts the next token in a given sequence of text using self-attention mechanisms.

The model processes input text by converting words into numerical tokens and embeddings. It uses positional embeddings to understand the order of tokens and self-attention to identify relationships between words in a sequence.

The Transformer architecture learns patterns from training text and predicts the most probable next token based on the given context.

### Technologies Used

- Python
- TensorFlow / Keras
- NumPy
- Matplotlib
- Scikit-learn
- Google Colab
- Transformer Architecture
- Self-Attention Mechanism

### Implementation Steps

1. Import the required Python libraries.
2. Prepare and load the text dataset.
3. Preprocess the text by converting it into lowercase and removing unnecessary characters.
4. Perform tokenization and create a vocabulary with numerical token IDs.
5. Divide the text data into training, validation, and testing sets.
6. Generate input sequences and corresponding next-token targets.
7. Create token embeddings and positional embeddings.
8. Implement the multi-head self-attention mechanism with causal masking to prevent the model from accessing future tokens.
9. Build the Transformer block using residual connections, layer normalization, and a feed-forward neural network.
10. Compile the model using the Adam optimizer and categorical prediction loss.
11. Train the Transformer model using the prepared text sequences.
12. Evaluate the model using testing data and calculate accuracy and Top-5 accuracy.
13. Visualize training and validation accuracy and loss.
14. Test the trained model using custom text inputs and display the predicted next tokens.

### Expected Outcome

The trained Transformer model predicts the most probable next token based on the input text sequence. It demonstrates how self-attention helps language models identify relationships between tokens and learn contextual patterns from text data.

---

## How to Run the Projects

1. Open the corresponding Google Colab notebook.
2. Run the code cells in sequential order.
3. Ensure the required datasets are available and dataset paths are correctly configured.
4. Execute the preprocessing and model-building steps.
5. Train the model and evaluate its performance.
6. Test the trained model using sample inputs.
7. Analyze the results using evaluation metrics and visualizations.

## Conclusion

These three projects demonstrate the practical implementation of different deep learning techniques using Python and TensorFlow/Keras.

The ANN project introduces neural network training for structured data, the CNN project demonstrates image classification, and the Transformer project explores natural language processing through self-attention and next-token prediction.

Together, these projects provide practical experience in data preprocessing, neural network architecture design, model training, evaluation, and prediction across structured data, image processing, and text processing applications.
