# Financial News Sentiment Analysis using NLP 📰

## 📌 Project Overview

This project focuses on analyzing financial news headlines and classifying their sentiment using Natural Language Processing (NLP) and Machine Learning techniques.

The project uses a financial news dataset containing text and sentiment labels. The text data is processed and transformed into numerical features using TF-IDF Vectorization.

A Multinomial Naive Bayes classifier is implemented to predict the sentiment of financial news.

## 🎯 Project Objectives

- Analyze financial news text.
- Perform text preprocessing and cleaning.
- Convert text into numerical features.
- Apply NLP techniques for sentiment classification.
- Build a Machine Learning classification model.
- Optimize model parameters using GridSearchCV.
- Evaluate model performance using accuracy.

## 📂 Dataset Information

The dataset contains:

- **Text:** Financial news content.
- **Sentiment:** Sentiment category associated with the news.

The sentiment labels are used as the target variable for classification.

## ⚙️ Project Workflow

### 1. Data Collection
- Imported the dataset using Pandas.
- Loaded the CSV file into a DataFrame.
- Examined the dataset structure and dimensions.

### 2. Data Preprocessing
- Checked dataset information and missing values.
- Cleaned text using Regular Expressions.
- Removed special characters and numbers.
- Removed words containing fewer than three characters.
- Converted text into lowercase.
- Applied tokenization.
- Used Snowball Stemming for word normalization.

### 3. Feature Extraction
- Applied TF-IDF (Term Frequency-Inverse Document Frequency).
- Converted text data into numerical feature vectors.
- Prepared the features for Machine Learning.

### 4. Model Building
Implemented Multinomial Naive Bayes for sentiment classification.

### 5. Model Evaluation
- Split the dataset into training and testing sets.
- Generated sentiment predictions.
- Evaluated model performance using Accuracy Score.

### 6. Hyperparameter Tuning
- Implemented GridSearchCV.
- Explored different TF-IDF n-gram ranges.
- Tuned Multinomial Naive Bayes alpha values.
- Used 5-fold cross-validation.

## 🛠️ Tools & Technologies

### Programming Language
- Python

### Libraries
- Pandas
- NLTK
- Scikit-learn
- Regular Expressions (RE)

### NLP Techniques
- Text Cleaning
- Tokenization
- Stop Words
- Snowball Stemming
- TF-IDF Vectorization

### Machine Learning
- Multinomial Naive Bayes
- Train-Test Split
- GridSearchCV
- Model Evaluation

### Development Environment
- Google Colab
- Jupyter Notebook

## 📚 Key Learning Outcomes

- Gained practical experience in Natural Language Processing.
- Learned text cleaning and preprocessing techniques.
- Understood tokenization and stemming.
- Learned how TF-IDF converts text into numerical features.
- Implemented a Naive Bayes classification model.
- Practiced hyperparameter tuning using GridSearchCV.

## 📁 Project Files

| File | Description |
|---|---|
| financial_news_sentiment_analysis.py | Python project implementation |
| README.md | Project documentation |
| requirements.txt | Required Python libraries |

## 👩‍💻 Author

**Rumana**

Aspiring Data Scientist | Data Analytics | Machine Learning

⭐ Thanks for visiting my project!
