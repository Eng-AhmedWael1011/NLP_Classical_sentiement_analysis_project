# NLP Sentiment Analysis API

A modular NLP sentiment analysis application built using classical NLP techniques, FastAPI, and a lightweight frontend interface.

This project started as a learning-focused NLP pipeline and gradually evolved into a complete ML application with:

* preprocessing pipelines
* feature engineering
* model training
* evaluation
* inference serving
* FastAPI deployment
* frontend integration

---

# Project Overview

This project classifies movie reviews into:

* Positive
* Negative

The system supports:

* live sentiment prediction
* REST API inference
* frontend interaction
* reusable ML pipelines

---

# Tech Stack

## Machine Learning & NLP

* Python
* Scikit-learn
* TF-IDF Vectorization
* Word2Vec Embeddings
* Logistic Regression
* spaCy
* NumPy
* Pandas

---

## Backend

* FastAPI
* Uvicorn

---

## Frontend

* React
* Vite
* Tailwind CSS

---

# Project Architecture

```text
Frontend (React)
        ↓
FastAPI Backend
        ↓
Inference Pipeline
        ↓
Preprocessing
        ↓
Vectorization
        ↓
Model Prediction
        ↓
JSON Response
```

---

# Project Structure

```text
sentiment-analysis-project/
│
├── data/
│   ├── raw/
│   └── processed/
│
├── notebooks/
│   ├── 01_eda.ipynb
│   ├── 02_preprocessing.ipynb
│   ├── 03_modeling.ipynb
│   └── 04_experiments.ipynb
│
├── models/
│   ├── logistic.pkl
│   └── vectorizer.pkl
│
├── src/
│   ├── preprocessing.py
│   ├── features.py
│   ├── train.py
│   ├── evaluate.py
│   ├── inference.py
│   │
│   └── api/
│       └── main.py
│
├── frontend/
│
├── reports/
│
├── requirements.txt
└── README.md
```

---

# Features

## NLP Preprocessing

* text cleaning
* lowercasing
* regex filtering
* stopword removal
* lemmatization
* punctuation cleaning

---

## Feature Engineering

Implemented and compared:

### TF-IDF

Classical sparse representation using word frequency statistics.

### Word2Vec

Dense semantic embeddings using averaged word vectors.

---

## Model Training

Implemented:

* Logistic Regression
* Multinomial Naive Bayes
* LinearSVC

---

## Evaluation

Metrics used:

* Accuracy
* Precision
* Recall
* F1-Score
* ROC-AUC
* Confusion Matrix

---

## Deployment

* FastAPI REST API
* interactive Swagger documentation
* frontend integration
* real-time sentiment prediction

---

# API Endpoints

## Root Endpoint

```http
GET /
```

Response:

```json
{
  "message": "Sentiment API Running"
}
```

---

## Prediction Endpoint

```http
POST /predict
```

Request:

```json
{
  "review": "This movie was amazing"
}
```

Response:

```json
{
  "sentiment": "Positive",
  "confidence": 0.99
}
```

---

# Running the Project

## 1. Clone Repository

```bash
git clone <your-repo-link>
cd sentiment-analysis-project
```

---

## 2. Install Dependencies

```bash
pip install -r requirements.txt
```

---

## 3. Run Training

```bash
python -m src.train
```

---

## 4. Start FastAPI Backend

```bash
python -m uvicorn src.api.main:app --reload
```

---

## 5. Open API Docs

```text
http://127.0.0.1:8000/docs
```

---

## 6. Run Frontend

```bash
cd frontend
npm install
npm run dev
```

---

# Key Learning Outcomes

This project was built mainly for:

* understanding NLP pipelines
* learning modular ML architecture
* understanding sparse vs dense representations
* experimenting with Word2Vec embeddings
* deploying ML models using FastAPI
* integrating frontend with ML backend

---

# Important NLP Insights Learned

## TF-IDF Limitations

* lacks semantic understanding
* relies heavily on word frequency
* weak contextual understanding

---

## Word2Vec Limitations

* averaging embeddings removes sequence structure
* weak handling of mixed sentiment
* lacks contextual understanding

---

## Why Transformers Matter

This project highlighted the limitations of classical NLP pipelines and motivated future improvements using:

* RNN/LSTM architectures
* transformer-based models
* contextual embeddings

---

# Future Improvements

Planned future upgrades:

* LSTM implementation
* Transformer/BERT implementation
* better confidence calibration
* Docker deployment
* CI/CD integration
* cloud deployment
* vector database integration
* attention visualization

---

# Example UI

The application includes:

* frontend text input
* live prediction display
* confidence score visualization
* FastAPI backend integration

---

# Status

## Current Version

V1 — Classical NLP Pipeline + FastAPI Deployment

---

# Author

Ahmed Wael

Front-End Developer & Aspiring Machine Learning Engineer
