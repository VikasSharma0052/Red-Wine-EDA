# Red Wine Quality Analysis – Python EDA

## Project Overview

This project focuses on analyzing red wine quality using Python. The main purpose of this analysis is to understand how different chemical properties of wine are related to its overall quality.

I explored the dataset, checked its structure, handled duplicate records, and used different visualizations to understand the relationship between wine characteristics and quality ratings.

## Dataset Information

- **Dataset:** Red Wine Quality
- **File:** `winequality-red.csv`
- **Total Records:** 1,599
- **Total Columns:** 12
- **Target Column:** Quality

The dataset contains different physicochemical properties of red wine, including fixed acidity, volatile acidity, citric acid, residual sugar, chlorides, sulphates, alcohol, and other chemical measurements.

## Tools & Technologies

- Python
- Pandas – Data handling and analysis
- Seaborn – Data visualization
- Matplotlib – Creating charts and plots
- Jupyter Notebook

## Data Cleaning & Preparation

Before starting the analysis, I checked the dataset to understand its structure and identify any data quality issues.

The following steps were performed:

- Checked the dataset using `head()`, `info()`, and `describe()`.
- Checked for missing values and found none.
- Identified 240 duplicate records.
- Removed duplicate records using Pandas.
- After removing duplicates, the dataset contained 1,359 rows and 12 columns.

## Exploratory Data Analysis

After cleaning the data, I explored different features to understand their relationship with wine quality.

The analysis included:

- Checking the distribution of wine quality ratings.
- Analyzing the correlation between different chemical properties.
- Exploring how alcohol content varies across different quality ratings.
- Using a correlation heatmap to identify positive and negative relationships.
- Creating a box plot to compare alcohol content across wine quality categories.

## Key Insights

- Most wines in the dataset received quality ratings of 5 and 6.
- Alcohol showed the strongest positive correlation with wine quality (0.48).
- Volatile acidity showed the strongest negative correlation with wine quality (-0.40).
- Sulphates also showed a positive relationship with wine quality.
- The box plot showed that wines with higher quality ratings generally had higher alcohol content.

## Visualizations

The project includes the following visualizations:

- Wine Quality Distribution ![Heatmap Visualization](Images/Heatmap.png)

- Correlation Heatmap ![Barplot Visualization](Images/Barplot.png)
- Alcohol Content by Wine Quality (Box Plot) ![Boxplot Visualization](Images/Boxplot.png)

## Conclusion

Through this project, I explored the different chemical properties of red wine and their relationship with wine quality.

The analysis showed that alcohol content and volatile acidity had the strongest correlations with the quality ratings among the features examined.

This project helped me practice data cleaning, exploratory data analysis, correlation analysis, and data visualization using Python.
