# Sentiment-Analysis-on-myXL-Reviews-NLP-

## Project Overview
This project applies Natural Language Processing (NLP) techniques to analyze customer reviews of the myXL app (a self-care app by XL Axiata, Indonesia). 
#### The goal is to classify reviews into positive, neutral, or negative sentiments and gain insights into customer perceptions.

The dataset was scraped directly from the Google Play Store using Python libraries, ensuring that the analysis reflects authentic customer feedback.

### Dataset Information

Source: Google Play Store (myXL app reviews)

Collection method: Web scraping with Python

Language: Mostly Indonesian (Bahasa Indonesia)

Labels:

- Positive

- Neutral

- Negative

### Tech Stack

- NLTK, Sastrawi → Text preprocessing (tokenization, stemming, stopwords)

- TensorFlow / Keras → Deep learning models

### Workflow

- Data Collection → Scraping reviews from the Google Play Store (myXL app).

- Preprocessing → Cleaning text, stopword removal, stemming (Bahasa Indonesia).

- Exploratory Data Analysis (EDA) → Word frequency, sentiment distribution, review patterns.

- Modeling → Classical ML & deep learning models for sentiment classification.

- Evaluation → Accuracy, precision, recall, F1-score.

- Insights → Identifying customer pain points and strengths.

### Results

Deep learning approach outperformed traditional machine learning in accuracy.

Provided insights into common issues (e.g., mahal or expensive, lemot or slow loading) and strengths (e.g., promo).
