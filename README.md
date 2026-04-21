# 🛍️ Online Shoppers Purchase Prediction

Machine learning project that predicts whether a website visitor will make a purchase.

## Problem
E-commerce businesses want to identify visitors likely to buy so they can target them with marketing.

Goal: Predict **Revenue (True/False)** from user behaviour.

## Dataset
UCI Online Shoppers Purchasing Intention Dataset.

Contains behavioural metrics such as:
- Page visits
- Time on site
- Bounce rate
- Exit rate
- Page value

## Workflow
1. Exploratory Data Analysis
2. Feature engineering
3. Correlation analysis
4. Handling class imbalance
5. Model training

## Model
Random Forest Classifier

Key parameters:
- 500 trees
- class_weight = balanced

## Results

Accuracy: **90%**

Class performance:

- Non-buyers recall: 97%
- Buyers recall: 51%

Model successfully identifies potential buyers.

## Business value
This model can help:
- Target ads
- Personalize offers
- Increase conversion rate

