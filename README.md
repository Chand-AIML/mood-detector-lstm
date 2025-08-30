# Mood Detector - Sentiment Analysis using LSTM

This project analyzes tweets and classifies them as **Positive**, **Negative**, or **Neutral** using an LSTM model.

## Problem Statement
Given a tweet, predict its sentiment (positive, negative, or neutral).

## Dataset
- Used [Sentiment140 dataset](https://www.kaggle.com/kazanova/sentiment140).
- Columns used: `text` and `label` (0 = Negative, 2 = Neutral, 4 = Positive).

## Approach
1. **Text Cleaning** – Lowercased all text, removed hashtags, mentions, links, emojis, and punctuation.  
2. **Tokenization & Padding** – Converted text to sequences using Keras Tokenizer and standardized length with padding.  
3. **Model Building** – LSTM-based deep learning model with Embedding → LSTM → Dense layers.  
4. **Training & Evaluation** – Used categorical crossentropy loss, plotted accuracy/loss graphs, evaluated with test data.  

## Results
- Achieved good accuracy on test data.  
- Sample predictions:  
  - *“This app is amazing!” → Positive*  
  - *“Worst experience ever.” → Negative*  
  - *“It’s okay, nothing special.” → Neutral*  

## Tech Stack
- Python  
- TensorFlow / Keras  
- Pandas, NumPy  
- NLTK for text preprocessing  
