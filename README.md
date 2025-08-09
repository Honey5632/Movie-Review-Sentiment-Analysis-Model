# Movie Review Sentiment Analysis Model
This project implements a sentiment analysis model to classify movie reviews as either positive or negative. Users can input a movie review, and the model will predict its sentiment.

## Overview
This repository contains the code and resources for building and deploying a movie review sentiment analysis model. The model is trained on a dataset of movie reviews and utilizes various Natural Language Processing (NLP) techniques and machine learning algorithms to determine the sentiment expressed in a given review. The project includes a user-friendly interface built with Gradio, allowing anyone to interact with the trained model.

## Key Libraries and Technologies Used
pandas: For data manipulation and analysis.

scikit-learn: Specifically, train_test_split for splitting the dataset into training and testing sets.

TensorFlow/Keras:

Sequential for building the neural network model.

Dense for fully connected layers.

Embedding for creating word embeddings.

LSTM for handling sequential data.

Tokenizer for converting text into numerical sequences.

pad_sequences for ensuring all sequences have the same length.

load_model for loading a pre-trained model.

Gradio: For creating an interactive web interface for users to input movie reviews and receive sentiment predictions.

## Functionality
User Input: Allows users to enter their own movie review through a simple web interface.

Sentiment Prediction: The trained model analyzes the input review and predicts whether the sentiment is positive or negative.

Clear Output: The interface displays the predicted sentiment (positive or negative) to the user.

## Getting Started
Clone this repository:
```bash
git clone <repository_url>
```

## Install the required Python libraries:
```bash
pip install -r requirements.txt
```

## Run the Gradio application:
```bash
python app.py
```
(Assuming you have a script named app.py that loads the model and sets up the Gradio interface)

Open the URL provided in the console in your web browser to interact with the sentiment analysis model.

## What you can do?
### option 1
For a detailed walkthrough of the entire process, including data preprocessing and model training, please see the Movie_Sentiment_Analyzer.ipynb Jupyter Notebook.

### option 2
To skip the training process, you can use the pre-trained model.h5 and tokenizer.pkl files. Open the Model Train And Web Application.ipynb notebook, which is set up to load these files and immediately run the web application.
