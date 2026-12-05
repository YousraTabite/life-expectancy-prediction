# ANALYSIS — Models and technical results

[Project Overview](README.md) · [Raw Data](RAW_DATA.md) · [Data Exploration](DATA.md) · [Technical Analysis](ANALYSIS.md) · [Conclusions](CONCLUSIONS.md)

## Evaluation plan

I compared models using year-based splits: **2010–2015 for training**, **2016–2017 for validation**, and **2018–2019 for final testing**. I selected later models based on validation scores, then refitted the selected algorithms on 2010–2017 before reporting final test performance. Standardization and PCA were fitted using training data before validation predictions; scaling inside the SVM and neural-network pipelines prevented the validation data from affecting scaling parameters.

**Important limitation:** The 2018–2019 observations were already used for evaluation in earlier milestones. The milestone-to-milestone comparison is useful, but it should not be treated as a new fully independent test of the project as a whole.

## Regression models

In [linear_regression.ipynb](linear_regression.ipynb), GDP alone performed much better after taking its logarithm. Adding healthcare, water, and vaccination features improved validation MAE further. [advanced_analysis.ipynb](advanced_analysis.ipynb) tested a Random Forest regressor and a small neural network against linear regression.

| Regression model | Validation MAE (years) | RMSE (years) | R² |
|---|---:|---:|---:|
| Linear Regression | 2.918 | 3.757 | 0.776 |
| Random Forest | **2.028** | **2.949** | **0.862** |
| Neural Network (MLP) | 2.366 | 3.149 | 0.843 |

![Validation MAE comparison for regression models](assets/model_comparison.png)

The Random Forest regression configuration used **150 trees**, a maximum tree depth of **10**, a minimum of **3 samples per leaf**, and `random_state=42`. The neural-network regression baseline used a **16-neuron hidden layer** with regularization and feature scaling. These were tried settings, not an exhaustive hyperparameter search.

## Classification models

I defined three target classes: Low (below 65 years), Medium (65 to under 75), and High (75+). I used the same four indicators. In [classification.ipynb](classification.ipynb), I started with a decision tree limited to a maximum depth of **4**. It achieved **0.776** validation accuracy and **0.773** weighted F1. I then tried an RBF SVM with `C=1.0`, `gamma="scale"`, log-transformed GDP, and standardized features. The SVM improved validation accuracy to **0.795** and weighted F1 to **0.795**. These were starting settings, not the result of an extensive tuning search. In [advanced_analysis.ipynb](advanced_analysis.ipynb), Random Forest improved validation accuracy and weighted F1 compared with both SVM and the tested MLP.

| Classifier | Validation accuracy | Weighted F1 |
|---|---:|---:|
| SVM (RBF) | 0.795 | 0.795 |
| Random Forest | **0.840** | **0.840** |
| Neural Network (MLP) | 0.787 | 0.786 |

![Validation weighted F1 comparison for classifiers](assets/classification_comparison.png)

The final Random Forest classifier also used **150 trees**, maximum depth **10**, and at least **3 observations per leaf**. It was selected based on validation weighted F1. The MLP was tested as a comparison, but it was not the best model with the tested settings.

## Final test results (2018–2019)

| Metric | Earlier baseline | Selected Random Forest |
|---|---:|---:|
| Regression MAE | 2.892 years (linear regression) | **2.069 years** |
| Regression RMSE | 3.787 years | **2.860 years** |
| Regression R² | 0.771 | **0.869** |
| Classification accuracy | 79.6% (SVM) | **81.5%** |
| Weighted F1 | 0.798 | **0.815** |

The final Random Forest models were fitted using observations from 2010–2017, then evaluated on the later 2018–2019 observations. Predictions, a confusion matrix, and the actual-versus-predicted regression plot are available in [advanced_analysis.ipynb](advanced_analysis.ipynb).

## What did not work as well and what I changed

- **Raw GDP per capita in linear regression:** The relationship was curved. Transforming GDP with `log1p` gave a much better starting model.
- **Cluster-only prediction:** Cluster averages improved on the overall training mean but were weaker than linear regression: MAE **4.306** versus **2.918** years.
- **Using only two PCA components:** Helpful for plotting, but MAE **3.084** was higher than the full-feature linear model.
- **Decision Tree vs SVM:** The tree was less accurate on the validation set (77.6% vs 79.5%); the SVM improved recall for the Medium class.
- **Neural networks:** They were worth testing, but Random Forest scored better in validation on both tasks with the settings used.

## Challenges, limitations, and possible improvements

I had to combine multiple indicators on country and year, remove regional aggregates, handle missing values, and account for very different feature scales. I used a common cleaned dataset and kept later years separate during model selection. Some countries had unexpected feature combinations or large residuals, showing that four predictors cannot explain every country-year.

Further work could test country-held-out evaluation (to measure transfer to unseen countries), newer years, more health indicators, formal parameter searches, and repeated time-based validation. Since country-years from the same country recur, performance on these rows should not be presented as generalization to completely new countries. The model also describes **same-year association**, not causal effects or a multi-year forecast.
