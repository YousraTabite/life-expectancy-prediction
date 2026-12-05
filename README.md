# Life Expectancy Prediction

## Project Overview

This project explores how economic and healthcare factors can be used to predict life expectancy across different countries. The goal is to investigate whether combining information about GDP per capita, healthcare spending, drinking water access, and childhood vaccination coverage can improve predictions.

The project uses data from the World Bank, including health indicators sourced from WHO and UNICEF, covering the years 2010 to 2019.

## Final Project Documentation

This project was completed across three milestones. The notebooks contain the Python code, visualizations, and results from each stage of the analysis.

For the final submission, I organized my work into four additional documents:

- [Raw Data](RAW_DATA.md) - Where I found the data, how I collected it, and the original sources.
- [Data Exploration](DATA.md) - Data cleaning, visualizations, transformations, clustering, and PCA.
- [Technical Analysis](ANALYSIS.md) - Regression and classification models, results, comparisons, and limitations.
- [Conclusions](CONCLUSIONS.md) - My main findings, what I learned, and possible improvements.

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


---

## Milestone 2: Classification

For Milestone 2, I used classification models to predict life expectancy categories instead of predicting the exact number of years.

I divided life expectancy into three categories:

- **Low:** Less than 65 years
- **Medium:** 65 to less than 75 years
- **High:** 75 years or more

I used the same economic and healthcare features from Milestone 1.

### 3. classification.ipynb

In this notebook, I started by loading the cleaned dataset and creating the three life expectancy categories. I used data from 2010 to 2015 for training, 2016 to 2017 for validation, and 2018 to 2019 for testing.

I first trained a Decision Tree Classifier using GDP per capita, healthcare spending, drinking water access, and vaccination coverage.

I then tried an SVM classifier using log GDP per capita and scaled features to see if I could improve the results.

### Classification Model Comparison

| Model | Validation Accuracy | Weighted F1 |
|---|---:|---:|
| Decision Tree | 0.776 | 0.773 |
| SVM | 0.795 | 0.795 |

The SVM performed a little better overall, especially when predicting the Medium category.

### Final Classification Results

I selected the SVM as my final model and tested it on the 2018–2019 data.

- **Test Accuracy:** 79.6%
- **Weighted F1-score:** 0.798
- **Correct Predictions:** 293 out of 368

The model did best on the High category based on F1-score, while the Medium category was still the hardest to predict.

### What I Learned

One thing I found interesting was that the SVM performed better than the decision tree, even though both models used the same four original indicators.

I also learned that feature preparation matters. I used a log transformation for GDP per capita and standardized the features before training the SVM.

Overall, Milestone 2 helped me understand how classification models work and how to compare their performance using accuracy, precision, recall, F1-scores, and confusion matrices.


---

## Milestone 3: Advanced Analysis

### 4. advanced_analysis.ipynb

In this notebook, I explored the dataset further using clustering, dimensional analysis, anomaly detection, Random Forest, and neural networks.

I used the same dataset and features from the previous milestones to keep my results consistent.

### Clustering

I used K-Means clustering to group observations based on economic and healthcare indicators.

After comparing different numbers of clusters, two clusters gave the best silhouette score of 0.422.

The two clusters had average training life expectancies of 75.14 and 61.79 years. I found this interesting because the clusters were created without using life expectancy as an input.

### Dimensional Analysis (PCA)

I used Principal Component Analysis (PCA) to reduce the number of dimensions in my dataset.

The first two principal components explained approximately 80.4% of the variation in the predictors.

PCA helped me visualize the relationships between the features, although the regression model using all four features performed better than the model using only two principal components.

### Visualization and Predictive Findings

I created visualizations to better understand the clusters, prediction errors, and model performance.

Using cluster averages to predict life expectancy gave a validation MAE of 4.306 years, compared to 6.690 years when using the overall training average.

This suggests that grouping observations based on similar economic and healthcare conditions can provide useful information for prediction.

### Anomalous Data

I used Isolation Forest to identify unusual observations in the dataset. The model flagged 18 observations in the validation set.

I also examined observations where the linear regression model made large prediction errors. Some interesting examples were Naoero and Ukraine in 2016.

These differences could be related to factors that are not included in my dataset. I decided to keep these observations because unusual data does not necessarily mean incorrect data.

### Advanced Regression Models

| Model | Validation MAE | RMSE | R² |
|---|---:|---:|---:|
| Linear Regression | 2.918 | 3.757 | 0.776 |
| Random Forest | 2.028 | 2.949 | 0.862 |
| Neural Network | 2.366 | 3.149 | 0.843 |

Random Forest performed the best on the validation set, followed by the neural network.

### Advanced Classification Models

| Model | Validation Accuracy | Weighted F1 |
|---|---:|---:|
| SVM | 0.795 | 0.795 |
| Random Forest | 0.840 | 0.840 |
| Neural Network | 0.787 | 0.786 |

Random Forest also performed the best for classification, so I selected it for both final evaluations.

### Final Model Results

| Metric | Previous Milestones | Milestone 3 |
|---|---:|---:|
| Regression MAE | 2.892 | 2.069 |
| Regression RMSE | 3.787 | 2.860 |
| Regression R² | 0.771 | 0.869 |
| Classification Accuracy | 79.6% | 81.5% |
| Weighted F1-score | 0.798 | 0.815 |

The Random Forest models improved both regression and classification compared to my previous models.

The same test years were used in earlier milestones, so these results provide a historical comparison rather than a completely independent evaluation.

### What I Learned

One thing I found interesting during this milestone was that a more complicated model does not always give better results. I expected the neural network to perform better, but Random Forest worked better with this dataset and the settings I used.

Clustering and PCA helped me understand patterns in the data, while anomaly detection helped me identify observations that were more difficult to predict.

Overall, this project helped me understand how different machine learning techniques can be used to explore data and improve predictions. It also showed me that there are limitations to what we can predict using only four features.

## Final Project Summary

The Random Forest models gave me the best results overall.

For regression, my final model had an R² of 0.869 and an MAE of 2.069 years. For classification, the final model achieved 81.5% accuracy and a weighted F1-score of 0.815.

Compared to my first models, these results showed that trying different algorithms and preparing the data carefully helped improve predictions.

The project also showed me that GDP per capita, healthcare spending, drinking water access, and vaccination coverage can provide useful information for estimating life expectancy. However, there are other factors that my dataset does not include, so the predictions are not perfect.
