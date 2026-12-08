
# Task 1: Iris Flower Classification

**Oasis Infobyte Internship | Data Science Track**

## About
This project classifies iris flowers into three species (Setosa, Versicolor, Virginica) using their sepal and petal measurements.

## Dataset
The Iris dataset, loaded directly from scikit-learn (150 rows, 4 features, 3 species).

## What I did
1. Loaded the data and checked its shape, data types and missing values
2. Made a pairplot and box plots to see how the features differ by species
3. Split the data 80% training and 20% testing
4. Trained three models: Logistic Regression, KNN and Decision Tree
5. Checked each model with accuracy, a classification report and a confusion matrix
6. Compared the models and picked the best one

## Results
| Model | Accuracy |
|---|---|
| Logistic Regression | 1.0 |
| KNN | 1.0 |
| Decision Tree | 1.0 |

All three models tied. I chose Logistic Regression because it is simple and fast.

## Key finding
Petal length and petal width are the best features for telling the species apart. Setosa is clearly separate, while Versicolor and Virginica overlap a little.

## Tools used
Python, pandas, matplotlib, seaborn, scikit-learn, Google Colab

## Files
- `Task1_Iris.ipynb`: the full notebook with code and explanations
- Screenshots of the charts (see the `screenshots` folder)       



      
