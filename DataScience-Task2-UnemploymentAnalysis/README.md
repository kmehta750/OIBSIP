# Task 2: Unemployment Analysis in India

**Oasis Infobyte Internship | Data Science Track**

## About
This project analyses unemployment in India across states and over time, with a focus on the impact of the COVID-19 lockdown.

## Dataset
"Unemployment in India" from Kaggle. It has the monthly estimated unemployment rate, number of employed people and labour participation rate for each state, from May 2019 to June 2020.

## What I did
1. Loaded the data, checked its shape and missing values
2. Cleaned column names, converted dates and removed empty rows
3. Found the average unemployment rate for each state and each month
4. Made a line chart of unemployment over time for 3 states
5. Made a bar chart of the top 10 states by average unemployment rate
6. Made a correlation heatmap for unemployment, employment and labour participation
7. Compared pre-COVID and post-COVID unemployment rates (split at 25 March 2020)
8. Wrote observations after each chart

## Key results
- Pre-COVID average unemployment rate: 9.51%
- Post-COVID average unemployment rate: 17.77%
- Highest unemployment states: __Tripura__, _Jharkand___, __Haryana__
- Peak month: April 2020

## Conclusion
The COVID-19 lockdown caused a sharp rise in unemployment across India, and some states were hit much harder than others. The unemployment rate fell again as restrictions eased.

## Tools used
Python, pandas, numpy, matplotlib, seaborn, Google Colab

## Files
- `Task2_Unemployment.ipynb`: full notebook with code and explanations
- Screenshots: line chart, top 10 bar chart, heatmap, pre vs post comparison
