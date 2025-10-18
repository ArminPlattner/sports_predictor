# Sports-Outcome Predictor (2025)

A Machine Learning project for predicting football match outcomes and performance-related statistics of the spanish "LaLiga". The project covers the entire ML pipeline, from **exploratory data analysis** and **data cleaning** to **multiclass classification** and **multi-task regression**.


## Project Overview

- **Objective:** Predict match outcomes and other performance metrics using historical football data.  
- **Tech Stack:** Python, NumPy, Pandas, Scikit-learn.
- **ML Methods (after pre processing):**
  - Classification: Random Forest, Support Vector Classifier (SVC), etc.
    - Hyperparameter tuning, SMOTE (Synthetic Minority Over-sampling Technique)
  - Regression: Lasso, ElasticNet, multi-task regression.

## Repository Structure

- **`Dataset/`** – Aggregated data covering the last 20 seasons.  
- **`Data_analysis&cleaning.ipynb`** – Notebook for exploratory data analysis and preprocessing.  
- **`model_v1(Classifier_evaluation).ipynb`** – Notebook with classification model evaluation.  
- **`model_v1(Regression).ipynb`** – Notebook for regression modeling.  
- **`Project Report.odt`** – Detailed project report including methodology, analysis, and results (most important document).  
- **`.ipynb_checkpoints/` & `.~lock.Project Report.odt#`** – Auto-generated or temporary files (can be ignored).

---

## Usage

1. Run `Data_analysis&cleaning.ipynb` to see preprocessing steps.  
2. Execute classification or regression notebooks to reproduce models and results.  

