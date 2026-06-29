# Resume Screening & Candidate Ranking System

## Project Overview

This project is a Machine Learning and NLP-based Resume Screening System that automatically analyzes resumes, predicts job categories, and ranks candidates based on their relevance to a given job description.

## Features

* Resume text preprocessing and cleaning
* TF-IDF feature extraction
* Resume category classification
* New resume prediction
* Candidate ranking using cosine similarity
* NLP-based resume analysis

## Technologies Used

* Python
* Pandas
* NumPy
* NLTK
* Scikit-learn
* Jupyter Notebook

## Dataset

Resume Dataset (Kaggle)

Dataset Columns:

* ID
* Resume_str
* Resume_html
* Category

## Workflow

1. Load Resume Dataset
2. Clean and preprocess resume text
3. Convert text into TF-IDF vectors
4. Encode resume categories
5. Train Machine Learning model
6. Evaluate model performance
7. Predict category for new resumes
8. Rank candidates using similarity scores

## Results

* Processed 2484 resumes
* Classified resumes into 24 categories
* Achieved approximately 69% classification accuracy
* Successfully implemented candidate ranking based on job relevance

## Project Structure

FUTURE_ML_03/
│
├── datasets/
│ └── Resume.csv
│
├── notebooks/
│ └── resume_screening.ipynb
│
├── screenshots/
│ ├── dataset_loading.png
│ ├── cleaning.png
│ ├── tfidf.png
│ ├── accuracy.png
│ ├── prediction.png
│ └── ranking.png
│
└── README.md

## Conclusion

This project demonstrates how Natural Language Processing (NLP) and Machine Learning can be used to automate resume screening, classify resumes, and rank candidates based on job requirements, reducing manual effort in recruitment processes.
