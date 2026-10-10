# Life Expectancy Prediction

## Project Overview

This project explores how economic and healthcare factors can be used to predict life expectancy across different countries. The goal is to investigate whether combining information about GDP per capita, healthcare spending, drinking water access, and childhood vaccination coverage can improve predictions.

The project uses data from the World Bank, including health indicators sourced from WHO and UNICEF, covering the years 2010 to 2019.

## Dataset

The dataset includes the following variables:

- **Life Expectancy:** The target variable, measured in years.
- **GDP per Capita:** Economic output per person.
- **Healthcare Expenditure:** Healthcare spending as a percentage of GDP.
- **Water Access:** Percentage of the population with access to basic drinking water services.
- **Vaccination Coverage:** Percentage of children receiving the third dose of the DPT vaccine.

After cleaning the data and removing missing values, the final dataset contains **1,869 observations**.

## Project Notebooks

### 1. initial_exploration.ipynb

This notebook focuses on exploring and preparing the dataset.

I collected data from the World Bank API, combined the indicators, checked for missing values, and removed regional aggregates.

I also created scatter plots to investigate relationships between the predictors and life expectancy.

Some interesting findings were:

- GDP per capita showed a clear positive relationship with life expectancy.
- Drinking water access also showed a positive relationship.
- Healthcare spending as a percentage of GDP had a less consistent relationship.
- Vaccination coverage showed a generally positive relationship, although there was considerable variation.

After cleaning the dataset, I created training and testing sets based on year.

### 2. linear_regression.ipynb

This notebook focuses on building and evaluating linear regression models.

I started with a simple model using GDP per capita as the only predictor. I then tried improving the model by applying a logarithmic transformation to GDP and adding healthcare indicators.

**Validation Results:**

| Model | MAE | RMSE | R² |
|---|---:|---:|---:|
| Original GDP | 5.245 | 6.247 | 0.381 |
| Log GDP | 3.399 | 4.254 | 0.713 |
| Log GDP + Healthcare Indicators | 2.918 | 3.757 | 0.776 |

The third model performed the best on the validation set.

## Final Model Results

The selected model was retrained using data from 2010 to 2017 and evaluated using the test data from 2018 to 2019.

**Final Test Results:**

- **MAE:** 2.892 years
- **RMSE:** 3.787 years
- **R²:** 0.771

The final model predicted life expectancy with an average absolute error of approximately 2.89 years.

## Conclusion

The results suggest that combining economic and healthcare indicators can improve life expectancy predictions compared to using GDP per capita alone.

One of the most interesting findings was that using log GDP improved the model considerably, even before adding more predictors.

Overall, this project helped me practice data collection, cleaning, visualization, linear regression, and model evaluation using real-world data.

The results show predictive relationships rather than proving that these factors directly cause changes in life expectancy.

## Data Sources

- [World Bank – World Development Indicators](https://data.worldbank.org/)
- [World Health Organization – Global Health Observatory](https://www.who.int/data/gho)