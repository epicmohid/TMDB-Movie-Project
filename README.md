# TMDB Movie Data Analysis & Machine Learning Project

**Course:** Programming for AI  
**Instructor:** Mahhek Tahir  
**Team Roll Numbers:** 25L-0034, 25L-2002  
**Official Random Seed:** `34`

## Overview
An end-to-end data science and supervised machine learning pipeline built using data collected from **The Movie Database (TMDB) API** (2016–2026). The project covers API scraping, data cleaning, controlled missing-value imputation, Exploratory Data Analysis (EDA), skewness and IQR outlier treatment, feature engineering, regression modeling to predict box office `revenue`, and model interpretation.

## Repository Structure
```text
TMDB-Movie-Project/
├── .gitignore
├── README.md
├── data/
│   ├── raw/
│   │   └── raw_movies.csv              # Unmodified API dataset (1,100 movies)
│   └── processed/
│       ├── working_missing_5pct.csv    # Working copy with 5% artificial missingness
│       └── cleaned_movies.csv          # Cleaned & encoded modeling dataset (899 movies)
├── notebooks/
│   ├── 01_data_collection.ipynb        # TMDB API scraping & SHA-256 verification log
│   ├── 02_eda_and_cleaning.ipynb       # Cleaning, EDA, skewness, IQR capping & encoding
│   └── 03_model_training.ipynb         # Train/test split, models, tuning & advanced techniques
└── reports/
    └── final_report.pdf                # Final project report
