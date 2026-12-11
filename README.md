# House Price Prediction -- Exploratory Data Analysis (EDA) Project

## Project Overview

This project explores a house-sales dataset using Python to understand
how property characteristics are associated with residential sale
prices. The analysis focuses on property size, room configuration,
quality, condition, waterfront status and location-related attributes.

## Objectives

-   Understand the structure and characteristics of the dataset.
-   Check data types, summary statistics, missing values and duplicate
    records.
-   Examine house-price distribution and identify potential outliers.
-   Explore relationships between price and property features.
-   Communicate patterns using visualizations, correlation analysis and
    pivot tables.

## Tools & Libraries

-   Python
-   Jupyter Notebook
-   Pandas
-   NumPy
-   Matplotlib
-   Seaborn

## Dataset

**File:** `kc_house_data.csv`

The dataset contains **21,613 rows and 21 columns**. Each row represents
a property-sale record. Fields cover sale information, bedrooms,
bathrooms, floors, living and lot areas, condition, grade, waterfront,
view, construction and renovation years, geographic location, and nearby
property measurements.

## Data Cleaning & Preparation

-   Loaded the CSV file into a Pandas DataFrame.
-   Inspected records, dimensions, data types and descriptive statistics
    using `head()`, `shape`, `info()` and `describe()`.
-   Converted the `date` column to datetime format.
-   Standardized column names to lowercase.
-   Confirmed there were no missing values and no fully duplicated rows.
-   Identified 177 repeated ID values. The corresponding records had
    different sale dates and prices, so they were retained as separate
    transactions.
-   Used the IQR method to flag potential price outliers. The 1,146
    flagged records (approximately 5.3%) were inspected and retained.
-   Applied `np.log1p(price)` to create a log-transformed price variable
    and reduce skewness.

## EDA Questions

1.  How are house prices distributed, and are there potential outliers?
2.  How are bedrooms, bathrooms, living area, lot area and floors
    distributed?
3.  How does price vary with bedrooms, bathrooms, living area and number
    of floors?
4.  How are grade, waterfront status and view rating related to sale
    price?
5.   How does price vary across construction years?
6.   Which numerical features show stronger correlations with price?
7.  How do average prices differ across grade, waterfront and floor
    categories?

## Key Findings

-   The dataset contains **21,613 records and 21 columns**, with **0
    missing values** and **0 fully duplicated rows**.
-   There are **177 repeated ID values**; the inspected records
    represent different transactions and were retained.
-   House prices are strongly right-skewed. The `np.log1p()`
    transformation reduced skewness from **4.02 to 0.43**.
-   The IQR method flagged **1,146 potential price outliers (about
    5.3%)**. High-price records were retained after inspection.
-   Larger living areas generally correspond to higher recorded prices.
-   Higher-grade houses generally have higher prices. Average recorded
    price rises across the grade groups shown in the pivot analysis,
    from **402,590 for grade 7** to **3,709,615 for grade 13**.
-   Waterfront properties have a higher average recorded price
    (**1,661,876**) than non-waterfront properties (**531,564**) in this
    dataset.
-   The correlation heatmap reports positive correlations with price for
    living area (**0.70**), grade (**0.67**) and bathrooms (**0.53**).
-   Among the listed floor categories, **2.5 floors** has the highest
    average recorded price (**1,060,346**).

These are descriptive findings; observed relationships do not establish
causation.

## Conclusion

The EDA provides a structured understanding of the house-sales dataset
and its data quality. Visualizations, correlation analysis and pivot
tables highlight relationships between sale price and property
characteristics, particularly living area, grade and waterfront status.
The analysis provides a foundation for a future machine-learning stage
to train and evaluate a house-price prediction model.

**Project scope:** This repository documents exploratory data analysis
only. The supplied notebook does not report a trained machine-learning
model, prediction results, or performance metrics such as MAE, RMSE or
R².
