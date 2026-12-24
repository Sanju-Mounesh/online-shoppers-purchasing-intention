# Predicting Online Shoppers' Purchasing Intention

Exploratory data analysis and machine learning on 12,330 online shopping sessions to understand which browsing behaviours are associated with completed purchases.

## Overview
- Dataset: 12,330 sessions, 18 features (page views, browsing duration, bounce/exit rates, visitor type, month, and more)
- Goal: predict whether a session ends in a purchase, and segment shopper behaviour

## Approach
- Data cleaning, preprocessing and exploratory data analysis with Pandas and Matplotlib
- Logistic Regression classification, including a class-weighted variant to handle class imbalance, evaluated with accuracy, precision, recall and F1-score
- K-Means clustering on product page views and browsing duration, evaluated with silhouette and Calinski-Harabasz scores

## Results
| Model | Result |
| --- | --- |
| Logistic Regression | 84.43% accuracy |
| Logistic Regression (class-balanced) | 62.04% accuracy, with improved recall on the minority purchase class |
| K-Means (2 clusters) | Silhouette score 0.6767 |

## Tech stack
Python · Pandas · NumPy · Scikit-learn · Matplotlib · Jupyter Notebook

## How to run
Open `online_shoppers_analysis.ipynb` in Jupyter and run the cells in order. Required packages: pandas, numpy, scikit-learn, matplotlib.
