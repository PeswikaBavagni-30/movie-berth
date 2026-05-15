# Movie Recommender System

## Overview
This project is a Movie Recommender System built using Python, Streamlit, NLP, and BERT embeddings. The system recommends movies similar to a selected movie using content-based filtering and cosine similarity.

The recommender analyzes movie metadata such as:
- genres
- keywords
- cast
- crew
- overview

and generates meaningful movie recommendations.

---

# Features
- Content-Based Movie Recommendation
- BERT Embedding Based Similarity
- Cosine Similarity Recommendation Engine
- Streamlit Web Interface
- NLP Text Preprocessing
- Fast Recommendation System

---

# Technologies Used
- Python
- Pandas
- NumPy
- Scikit-learn
- NLTK
- Transformers (BERT)
- PyTorch
- Streamlit
- Pickle

---

# Recommender System Types

## 1. Collaborative Filtering
Recommends items based on user behavior and preferences of similar users.

## 2. Content-Based Filtering
Recommends items based on similarity between item features.

This project uses:
### ✅ Content-Based Filtering

Movies are recommended based on similarity between movie content and metadata.

## 3. Hybrid Systems
Combination of collaborative and content-based filtering methods.

---

# Methodology

## Step 1 — Data Collection
Movie datasets used:
- `tmdb_5000_movies.csv`
- `tmdb_5000_credits.csv`

---

## Step 2 — Data Preprocessing
The following preprocessing steps are performed:
- Handling missing values
- Extracting genres, cast, crew, keywords
- Removing spaces
- Tokenization
- Stemming using PorterStemmer

---

## Step 3 — Tag Creation
Important movie information is combined into a single `tags` column.

Example:

```python
Action Adventure SciFi alien future spacewar
```

---

## Step 4 — BERT Embedding Generation
Movie tags are converted into dense vector representations using:

```python
bert-base-uncased
```

BERT captures semantic meaning and contextual relationships between words.

---

## Step 5 — Cosine Similarity
Cosine similarity is computed between movie embeddings.

Movies with higher cosine similarity are considered more similar.

---

## Step 6 — Recommendation
When a user selects a movie:
1. The movie embedding is retrieved
2. Similarity scores are calculated
3. Top 5 most similar movies are recommended

---

# Project Structure

```text
movie-recommender-system/
│
├── data/
│   ├── tmdb_5000_movies.csv
│   ├── tmdb_5000_credits.csv
│   └── movie_icon.jpg
│
├── model/
│   ├── movies.pkl
│   └── similarity_bert.pkl
│
├── main.py
├── train.ipynb
├── requirements.txt
└── README.md
```

---

# Installation

## Clone Repository

```bash
git clone https://github.com/PeswikaBavagni-30/movie-berth.git
```

## Move into Project Folder

```bash
cd movie-berth
```

## Install Dependencies

```bash
pip install -r requirements.txt
```

---

# Running the Application

Run the Streamlit app:

```bash
streamlit run main.py
```

Then open:

```text
http://localhost:8501
```

---

# Files Description

| File | Description |
|------|-------------|
| `main.py` | Streamlit application |
| `train.ipynb` | Model training notebook |
| `movies.pkl` | Processed movie data |
| `similarity_bert.pkl` | Cosine similarity matrix |
| `requirements.txt` | Required dependencies |

---

# NLP Techniques Used
- Tokenization
- Stemming
- Text Cleaning
- Bag of Words
- TF-IDF
- Word2Vec
- BERT Embeddings

---

# Machine Learning Concepts Used
- NLP
- Vectorization
- Embeddings
- Cosine Similarity
- Recommendation Systems

---

# Future Improvements
- Add collaborative filtering
- Add movie posters using TMDB API
- Deploy on cloud platform
- Add user authentication
- Add personalized recommendations

---

# Author
### Peswika Bavagni

---

# License
This project is for educational and learning purposes.