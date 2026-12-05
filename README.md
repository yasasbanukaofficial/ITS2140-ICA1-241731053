# ITS-2140 Machine Learning In-Class Assignment 01

## Student Details

| Field | Value |
| --- | --- |
| Student Name | Yasas Banuka |
| Student ID | 241731053 |
| GitHub Username | yasasbanukaofficial |

## Overview

This repository holds my submission for ITS-2140 Machine Learning In-Class Assignment 01. It contains the Part A digital study note and both Part B Google Colab notebooks.

## Repository Structure

| Path | Description |
| --- | --- |
| `notes/ITS2140_ICA1_241731053_note.pdf` | Part A digital study note covering Q1 to Q5 |
| `codes/task1_supervised_regression.ipynb` | Part B Task 1 regression models on the Auto MPG dataset |
| `codes/task2_unsupervised_clustering.ipynb` | Part B Task 2 clustering models on the Palmer Penguins dataset |
| `README.md` | Student details and repository overview |

## Summary of Results

### Part B Task 1 (Auto MPG Regression)

| Model | Test R2 | Test RMSE |
| --- | --- | --- |
| Simple Linear (horsepower) | 0.5660 | 4.7067 |
| Multiple Linear (5 features) | 0.7927 | 3.2525 |
| Polynomial Degree 2 (horsepower) | 0.6392 | 4.2915 |

### Part B Task 2 (Palmer Penguins Clustering)

| Method | Adjusted Rand Index |
| --- | --- |
| K-Means (k = 3) | 0.7928 |
| Hierarchical (single) | 0.6572 |
| Hierarchical (complete) | 0.8949 |
| Hierarchical (average) | 0.6375 |
| Hierarchical (ward) | 0.9159 |

## Tools Used

Python, NumPy, pandas, Matplotlib, scikit-learn, SciPy, and statsmodels.
