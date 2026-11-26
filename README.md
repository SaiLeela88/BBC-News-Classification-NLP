# BBC News Classification Using NLP and Machine Learning

## 📌 Project Overview

This project focuses on automatically classifying BBC news articles into their respective categories using Natural Language Processing (NLP) and Machine Learning techniques.

In today's digital world, a large amount of news content is published across different media platforms and websites. Manually categorizing these articles can be time-consuming and challenging.

To address this problem, this project develops an automated news classification system that analyzes the textual content of news articles and predicts their appropriate categories.

The project uses text preprocessing, TF-IDF feature extraction, and multiple Machine Learning classification algorithms to identify patterns in news articles and perform accurate categorization.

## 🎯 Business Problem

Manually categorizing a large volume of news articles creates several challenges:

- Time-consuming news classification.
- Difficulty managing large amounts of news content.
- Inconsistent classification due to manual interpretation.
- Challenges in identifying the correct category based on article content.
- Increased effort in organizing and managing news information.

## 🎯 Business Objectives

- Analyze BBC news article data.
- Understand textual patterns across different news categories.
- Clean and preprocess news article text.
- Convert text into numerical features using TF-IDF.
- Train multiple Machine Learning classification algorithms.
- Compare model performance and identify the best-performing model.
- Develop an automated news classification application.

## 📊 Dataset Information

The project uses the BBC News dataset.

**Dataset size:** 2,225 news articles.

**Features:**
- `category`: News category.
- `text`: News article content.

### News Categories

| Category | Number of Articles |
|---|---:|
| Sport | 511 |
| Business | 510 |
| Politics | 417 |
| Tech | 401 |
| Entertainment | 386 |
| **Total** | **2,225** |

## ⚙️ Technologies Used

- Python
- Jupyter Notebook
- Pandas
- NumPy
- NLTK
- Scikit-learn
- Gradio

## 🔍 Project Workflow

1. Business Understanding
2. Data Collection
3. Data Understanding
4. Data Cleaning
5. NLP Preprocessing
6. Train-Test Split
7. Feature Engineering
8. Model Building
9. Model Evaluation
10. Model Deployment

## 📝 NLP Text Preprocessing

Text preprocessing is performed to prepare news articles for Machine Learning.

The project includes:

- Converting text into lowercase.
- Removing HTML tags.
- Removing URLs.
- Removing special characters and numbers.
- Removing unnecessary spaces.
- Tokenization using NLTK.
- Removing English stopwords.
- Lemmatization using WordNetLemmatizer.

## 🔧 Feature Engineering

**TF-IDF (Term Frequency-Inverse Document Frequency)** is used to convert textual news articles into numerical feature vectors.

TF-IDF helps identify important words based on their frequency within a document and across the collection of documents.

## 🤖 Machine Learning Algorithms

Three classification algorithms are implemented and compared:

### 1. Multinomial Naive Bayes
A probabilistic classification algorithm commonly used for text classification.

### 2. Logistic Regression
A supervised Machine Learning algorithm used to classify news articles into multiple categories.

### 3. Linear Support Vector Machine (SVM)
A classification algorithm that identifies decision boundaries to separate different news categories.

## 📈 Model Evaluation

The models are evaluated using Accuracy Score to compare their classification performance.

The best-performing model is selected for the news classification application.

## 🚀 Model Deployment

The project uses Gradio to create an interactive news classification interface.

Users can enter or paste a news article, and the application predicts its category.

The final application supports five categories:

- Business
- Entertainment
- Politics
- Sport
- Tech

The trained TF-IDF vectorizer and SVM model are saved using Pickle for reuse.

## 📂 Project Structure

```text
BBC-News-Classification-NLP/
│
├── BBC News Classification Using NLP and Machine Learning.ipynb
├── bbc-text.csv
├── README.md
├── requirements.txt
└── .gitignore
```

## 🔮 Future Enhancements

- Experiment with advanced NLP techniques.
- Implement TF-IDF parameter optimization.
- Compare additional Machine Learning algorithms.
- Improve classification performance.
- Develop an enhanced news classification web application.
- Deploy the application for public access.

## 📝 Conclusion

This project demonstrates how Natural Language Processing and Machine Learning can be applied to automate news article classification.

By combining text cleaning, NLP preprocessing, TF-IDF feature extraction, and multiple classification algorithms, the project provides an automated approach to organizing news articles into meaningful categories.

The project also demonstrates the integration of a Machine Learning model with Gradio to create an interactive news classification application.

---

**Project Domain:** Natural Language Processing | Machine Learning | Text Classification

**Algorithms:** Naive Bayes, Logistic Regression, Linear SVM

**Feature Extraction:** TF-IDF

**Deployment:** Gradio

**Language:** Python
