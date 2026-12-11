# Handwritten Digit Classification (UCI Optical Digits)

**Name:** محمد منصور آل عباد  
**ID:** 446800427  

## Overview
This project compares four classical machine learning models on the **UCI Optical Recognition of Handwritten Digits** dataset (1,797 grayscale 8×8 images across digits 0–9).

## Files
- `uci_digits_ml.ipynb` — Google Colab notebook with data loading, preprocessing, model comparison, confusion matrix, and error analysis.
- `uci_optical_digits.csv` — Dataset exported from the UCI ML Repository (1,797 rows, 64 pixel features + target).

## Results (80/20 Stratified Split, 5-Fold CV)
| Model | 5-Fold CV Accuracy | Test Accuracy | Macro F1 | Test Errors |
| :--- | :---: | :---: | :---: | :---: |
| **SVM (RBF, C=3.0)** | **98.33%** | **98.06%** | **0.9805** | **7 / 360** |
| Logistic Regression | 97.01% | 97.22% | 0.9719 | 10 / 360 |
| KNN (k=5) | 97.49% | 96.39% | 0.9634 | 13 / 360 |
| Random Forest (100 trees) | 97.28% | 96.11% | 0.9607 | 14 / 360 |

## How to Run
1. Open `uci_digits_ml.ipynb` in Google Colab.
2. Upload `uci_optical_digits.csv` to the Colab session (or run directly—the notebook includes a fallback loader).
3. Click **Runtime → Run all**.
