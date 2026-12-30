# Restaurant Rating Analysis

Explores which restaurant details help predict a customer rating.

## Data
[Zomato Restaurants Data](https://www.kaggle.com/datasets/shrutimehta/zomato-restaurants-data) from Kaggle: 9,551 restaurants, of which 7,403 are rated.

## Features used
Votes, average cost for two, price range, table booking, online delivery and country code.

## Method
Decision Tree Regression (maximum depth 5), trained on 80% of the rated restaurants and tested on the other 20%.

## Results
| Measure | Score |
|---|---|
| R² | 0.551 |
| RMSE | 0.373 rating points |

The number of votes was the strongest predictor of rating. This shows a link, not that more votes cause a higher rating.

## Tools
Python, pandas, scikit-learn, Google Colab

## How to run
1. Open the notebook (the `.ipynb` file) in Google Colab.
2. Download `zomato.csv` from the data link above and upload it to Colab.
3. Choose Runtime, then Run all.
