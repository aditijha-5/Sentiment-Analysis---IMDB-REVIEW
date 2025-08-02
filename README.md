# Sentiment Analysis on IMDB Movie Reviews

> **Internship Task 4 – NLP Based Text Classification**  
> A machine learning model that classifies movie reviews as **positive** or **negative** using Natural Language Processing (NLP) techniques.

---

## Dataset

- **File**: `IMDB dataset.csv`
- **Columns**:
  - `text` – Raw movie review
  - `label` – Sentiment label (`0` = Negative, `1` = Positive)

---

## Project Objective

To build a sentiment classification model that:
- Cleans and processes raw movie reviews
- Converts text to numerical features using TF-IDF
- Trains a machine learning classifier to predict sentiment
- Visualizes model performance and frequent keywords

---

## Tools and Libraries

- Python 3.x
- Pandas, NumPy
- Scikit-learn
- NLTK (stopwords, lemmatization)
- TF-IDF Vectorizer
- Matplotlib, Seaborn
- WordCloud

---

## Workflow

### 1. Upload & Load Dataset
- File upload handled using Google Colab or local Jupyter

### 2. Text Preprocessing
- Lowercase conversion
- Removal of punctuation, URLs, digits
- Stopword removal
- Lemmatization

### 3. Feature Extraction
- Used **TF-IDF Vectorizer** to convert text into numeric form

### 4. Model Training
- Used **Multinomial Naive Bayes** classifier
- 80–20 train-test split

### 5. Evaluation
- Accuracy score
- Confusion matrix
- Classification report

### 6. Visualization
- Word clouds for positive and negative sentiment reviews

---

## Results

- **Accuracy**: ~85–90% on test data
- **Insights**:
  - Positive reviews include terms like *"excellent"*, *"amazing"*
  - Negative reviews include terms like *"boring"*, *"bad"*, *"worst"*
