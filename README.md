# Sephora Product Popularity Analysis

## Project Overview

This project analyzes 8,216 Sephora beauty products to understand which product characteristics are associated with higher customer engagement. Using K-Means clustering and Random Forest classification, the analysis explores product popularity based on price, customer ratings, brand, and product category.

The goal is to help Sephora's marketing team identify products that may be worth prioritizing in promotional campaigns.

## Dataset

The data was obtained from the [Sephora Products and Skincare Reviews dataset on Kaggle](https://www.kaggle.com/datasets/nadyinky/sephora-products-and-skincare-reviews).

- Original dataset: 8,494 products
- Cleaned dataset: 8,216 products
- Customer engagement measure: Number of loves
- Classification predictors: Price, rating, brand, and product category

## Tools and Technologies

- Python
- Pandas
- NumPy
- Matplotlib
- Scikit-learn
- Jupyter Notebook

## Methodology

- Cleaned and validated the dataset by checking for missing values, duplicate products, and invalid values.
- Used K-Means clustering to identify five groups of products based on price, ratings, reviews, and loves.
- Developed a Random Forest classification model to predict high and low customer engagement.
- Applied one-hot encoding to categorical features and used an 80/20 training and testing split.
- Evaluated model performance using accuracy, precision, recall, F1-score, cross-validation, and a confusion matrix.
- Examined feature importance and incorrect predictions to better understand model performance.

## Model Performance

| Model | Accuracy |
|---|---:|
| Baseline | 50.0% |
| Random Forest (Price and Rating) | 60.2% |
| Random Forest (All Four Features) | 74.6% |

Adding brand and product category improved prediction accuracy by 14.4 percentage points compared to using price and rating alone.

## Key Findings

- The Random Forest model achieved 74.6% accuracy and an F1-score of 0.747.
- Products priced at $25 or less had a high-engagement rate of 55.48%, compared to 32.86% for products priced over $100.
- Makeup had the highest observed high-engagement rate at 71.31%.
- Brand and product category provided additional predictive value when identifying high-engagement products.

These findings can help Sephora's marketing team identify product groups to consider when planning promotional campaigns.

## Limitations

The number of loves measures customer interest rather than actual sales. The dataset also does not account for product launch dates, marketing campaigns, or social media trends. Therefore, the results identify associations with customer engagement rather than causal relationships or future sales.

## How to Run

1. Clone or download this repository.
2. Download `product_info.csv` from the linked Kaggle dataset.
3. Place the CSV file in the same directory as the Jupyter Notebook.
4. Install the required Python libraries.
5. Open `sephora_popularity_analysis.ipynb` and run all cells.
