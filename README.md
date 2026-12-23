# Advanced House Price Regression

This project predicts house sale prices from a detailed set of property features. After careful missing value handling and encoding, Random Forest and Gradient Boosting models are compared.

## Dataset

Kaggle House Prices data (`train.csv`, `test.csv`).

## Results

| Model | MAE |
|---|---|
| Gradient Boosting | 15,820 |
| Average of both | 16,070 |
| Random Forest | 17,375 |

## Run

```
pip install -r requirements.txt
jupyter notebook advanced_house_prices.ipynb
```
