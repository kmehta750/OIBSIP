# Task 5: Sales Prediction using Python

**Oasis Infobyte Internship | Data Science Track**

## About
This project predicts product sales from the money spent on advertising through TV, Radio and Newspaper.

## Dataset
The classic Advertising dataset (200 rows). Each row has the advertising spend on TV, Radio and Newspaper, and the resulting sales.

## What I did
1. Loaded the data and checked its shape, missing values and statistics
2. Made a pairplot, scatter plots (sales vs each channel) and a correlation heatmap
3. Split the data 80% training and 20% testing
4. Trained Linear Regression as the baseline model
5. Trained Random Forest Regressor as a second model
6. Evaluated both models using MAE, RMSE and R2 score
7. Made a residual plot for the best model
8. Checked which advertising channel has the biggest impact on sales

## Results
| Model | MAE | RMSE | R2 |
|---|---|---|---|
| Linear Regression | ____ | ____ | ____ |
| Random Forest | ____ | ____ | ____ |

The better model was ____.

## Key findings
- TV has the strongest relationship with sales
- Radio has a medium effect
- Newspaper has almost no effect
- Putting more of the advertising budget into TV and Radio is likely to give better sales

## Tools used
Python, pandas, numpy, matplotlib, seaborn, scikit-learn, Google Colab

## Files
- `Task5_Sales.ipynb`: the full notebook with code and explanations
- Screenshots: pairplot, scatter plots, heatmap and residual plot
