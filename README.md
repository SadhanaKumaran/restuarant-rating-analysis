# Restaurant Rating Analysis

Explores which restaurant details help predict a customer rating.

## Data
[Zomato Restaurants Data](https://www.kaggle.com/datasets/shrutimehta/zomato-restaurants-data) from Kaggle: 9,551 restaurants, 7,403 of them rated.

## Method
Decision Tree Regression (maximum depth 5), trained on 80% of the rated data and tested on 20%.

## Results
- R²: 0.551
- RMSE: 0.373 rating points
- The number of votes was the strongest predictor of rating.

## How to run
1. Open `restaurant_rating_analysis.ipynb` in Google Colab.
2. Upload `zomato.csv`.
3. Choose Runtime, then Run all.
