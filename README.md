# TMDB Movie Data Analysis & Machine Learning Project

**Course:** Programming for AI  
**Instructor:** Mahhek Tahir  
**Team Roll Numbers:** 25L-0034, 25L-2002  
**Official Random Seed:** `34`

## Overview
An end-to-end data science and supervised machine learning pipeline built using data collected from **The Movie Database (TMDB) API** (2016–2026). The project covers API data collection, cleaning, controlled 5% artificial missingness and imputation, Exploratory Data Analysis (EDA), skewness and IQR outlier treatment, feature engineering, regression modeling to predict box office `revenue`, and model interpretation.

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
    └── TMDB Movie Project Report.pdf                # Final project report
```

## Pipeline Summary
1. **Data Collection (`01_data_collection.ipynb`):** Collected 1,100 unique movies (2016–2026) via TMDB's `/discover/movie` (sorted by `vote_count.desc`) and `/movie/{movie_id}` endpoints, logging `collected_at` timestamps and the raw file's SHA-256 fingerprint.
2. **Cleaning & EDA (`02_eda_and_cleaning.ipynb`):** Treated TMDB's `0` values in `budget` (160) and `revenue` (201) as missing, dropped 201 rows with missing target `revenue` (leaving 899 valid movies), demonstrated median imputation on a 5% artificial-missingness copy, applied `log1p` skewness checks and IQR capping, and engineered date, Boolean, count, and One-Hot Encoded genre/language features.
3. **Modeling & Evaluation (`03_model_training.ipynb`):** Applied an 80/20 train-test split (`SEED = 34`), fit `StandardScaler` and Forward/Backward Feature Selection strictly on training data, compared 3 regression models with 5-fold cross-validation, tuned Random Forest via `GridSearchCV`, and analyzed residuals.
4. **Advanced Techniques:**
   - **Yeo-Johnson Power Transform (`PowerTransformer`):** Reduced numerical feature skewness and evaluated before-and-after impact on Ridge Regression.
   - **Permutation Importance:** Evaluated true test-set R² drop per feature on the tuned Random Forest model.

## Baseline Model Results (Test Set)
| Model | Train R² | Test R² | 5-Fold CV R² | Test MAE | Test RMSE |
| :--- | :---: | :---: | :---: | :---: | :---: |
| Ridge Regression | 0.5761 | 0.5432 | 0.5428 | $126.84M | $194.63M |
| Random Forest (Default) | 0.9429 | 0.5527 | 0.5594 | $114.75M | $192.60M |
| Gradient Boosting | 0.8932 | 0.4644 | 0.5495 | $122.88M | $210.75M |

## Setup & Usage
1. **Clone the repository** and create a virtual environment:
   ```bash
   python -m venv venv
   venv\Scripts\activate
   ```
2. **Install dependencies:**
   ```bash
   pip install requests pandas numpy matplotlib seaborn scikit-learn jupyter python-dotenv
   ```
3. **Add your TMDB API key:** Create a `.env` file in the project root (ignored by Git):
   ```env
   TMDB_API_KEY=your_tmdb_v3_api_key_here
   ```
4. **Run the notebooks in order:** `01_data_collection.ipynb` → `02_eda_and_cleaning.ipynb` → `03_model_training.ipynb`.