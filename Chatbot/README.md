# Chatbot Project

A machine learning-based chatbot built with TensorFlow/Keras that uses intent recognition to provide intelligent responses.

## Project Structure

- `chatbot.ipynb` - Jupyter notebook containing the chatbot implementation and training code
- `chatbot_model.h5` - Trained neural network model
- `intents.json` - Intent definitions and training data for the chatbot
- `requirements.txt` - Python package dependencies

## Features

- Intent-based conversation system
- Neural network trained on intents.json
- Pre-trained model ready for inference
- Interactive demo with customer service capabilities
- Support for order status tracking and other intents

## Requirements

See `requirements.txt` for all dependencies. Key packages include:
- TensorFlow/Keras for deep learning
- NLTK for natural language processing
- NumPy for numerical computing
- scikit-learn for machine learning utilities

## Setup

1. Install dependencies:
```bash
pip install -r requirements.txt
```

2. Run the chatbot notebook:
```bash
jupyter notebook chatbot.ipynb
```

## Usage

The chatbot uses the pre-trained model (`chatbot_model.h5`) to classify user input into intents and generate appropriate responses based on `intents.json`.

### Example

```python
dialog_manager("What's my order status?")
# Output: "I can check order status. Please provide your order ID."
```

## Model Architecture

- Input layer: Bag of Words vector
- Hidden layer 1: 128 units with ReLU activation and 0.5 Dropout
- Hidden layer 2: 64 units with ReLU activation and 0.3 Dropout
- Output layer: Softmax activation for intent classification

## Training

The model is trained on 200 epochs with categorical cross-entropy loss and Adam optimizer.

## License

This project is open source and available under the MIT License.
