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

## Project Structure
(You can add a more detailed breakdown of your project files here, e.g.,)

app.py: Contains the Gradio application code for user interaction.

model.py: (Optional) Contains the code for building, training, and saving the sentiment analysis model.

trained_model/: (Optional) Directory to store the trained model files.

data/: (Optional) Directory to store the movie review dataset.

requirements.txt: Lists the Python dependencies.

README.md: The current file, providing an overview of the project.
