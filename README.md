# California Housing Price Prediction

## Project Overview

This project applies predictive analytics and machine learning to estimate median housing values using socioeconomic, demographic, and housing characteristics from the 1990 California Census dataset.

## Project Objectives

- Identify key factors associated with housing prices.
- Develop and compare regression models.
- Evaluate predictive performance.
- Identify the most influential predictive features.

## Dataset

- Source: 1990 California Census Housing Dataset
- Total observations: 20,640
- Target variable: median_house_value

## Methodology

### Data Preparation

- Missing value analysis
- Median imputation using training data only
- Categorical variable encoding
- Feature engineering
- Removal of target-derived features to prevent data leakage
- Train-test split

### Exploratory Data Analysis

- Housing price distribution
- Correlation analysis
- Income and housing price relationships
- Geographic and demographic analysis
- Identification of influential housing characteristics

### Machine Learning Models

Three regression algorithms were developed and compared:

- Linear Regression
- Decision Tree Regression
- Random Forest Regression

## Model Performance

| Model | R² | RMSE |
|---|---:|---:|
| Linear Regression | 0.6161 | $70,925 |
| Decision Tree | 0.4285 | $86,539 |
| Random Forest | 0.6945 | $63,268 |

Random Forest achieved the strongest predictive performance, explaining approximately 69.45% of the variation in median housing values in the test dataset.

## Key Findings

- Random Forest outperformed Linear Regression and Decision Tree Regression.
- Median income was the most influential predictive feature.
- Inland location, population, and housing age also contributed to model predictions.
- Removing target leakage produced more credible performance estimates.

## Business Applications

- Real estate market analysis
- Property valuation research
- Housing market segmentation
- Data-driven investment research
- Geographic market analysis

## Limitations and Future Improvements

- The dataset is based on historical census information from 1990.
- Results should not be interpreted as current property valuations.
- Additional economic and geographic variables could improve predictive performance.
- Future work could incorporate hyperparameter optimization and cross-validation pipelines.

## Tools and Technologies

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Google Colab
- Jupyter Notebook

## Running the Project

1. Download the Jupyter Notebook.
2. Open it in Google Colab.
3. Run the cells sequentially.
4. The dataset is loaded from an external GitHub URL.

## Author

**Matthieu Kabemba**

Master of Science in Business Analytics  
Franklin University

[Professional Analytics Portfolio](https://matt200-lab.github.io/)

[LinkedIn](https://www.linkedin.com/in/matthieu-kabemba-193b911a5)
