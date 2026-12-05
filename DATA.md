# DATA — Exploration and transformations

[Project Overview](README.md) · [Raw Data](RAW_DATA.md) · [Data Exploration](DATA.md) · [Technical Analysis](ANALYSIS.md) · [Conclusions](CONCLUSIONS.md)

## Dataset and cleaning

My cleaned dataset has **1,869 observations**, eight columns, and no missing values after filtering. The rows cover country-years from 2010 through 2019. The data collection, filtering, summary statistics, and original scatter plots are documented in [initial_exploration.ipynb](initial_exploration.ipynb).

I kept `Country`, `Country_Code`, and `Year` to identify observations. I used four numerical predictors for the models: GDP per capita, healthcare spending, drinking water access, and vaccination coverage. `Life_Expectancy` is the target rather than an input feature. I transformed GDP per capita using `log1p` because its relationship with life expectancy curved substantially on its original dollar scale.

![Relationship between GDP per capita and life expectancy](assets/gdp_life.png)

## Exploratory observations

- Countries with higher GDP per capita generally had higher life expectancy, but the relationship showed diminishing returns.
- Basic drinking water access showed a positive relationship with life expectancy; observations with nearly universal coverage still had a spread of life expectancy values.
- Healthcare spending as a percentage of GDP showed a less consistent simple relationship with life expectancy.
- DPT vaccination coverage generally related positively to life expectancy, but many observations with similar vaccination rates had quite different life expectancies.

These plots describe patterns, not evidence that an individual indicator caused the outcome.

## Clustering

I used standardized predictor features (with log-transformed GDP) for K-Means clustering. I did **not** use life expectancy to create the clusters. Of the tested cluster counts from two through six, **two clusters had the highest silhouette score (0.422)**. The training-set profiles were:

| Cluster | Observations | Average GDP per capita | Average water access | Average DPT coverage | Average life expectancy |
|---|---:|---:|---:|---:|---:|
| 0 | 763 | $21,077.61 | 95.70% | 94.37% | 75.14 years |
| 1 | 363 | $1,833.48 | 65.91% | 77.36% | 61.79 years |

![K-Means clusters shown in the first two PCA dimensions](assets/clustering_pca.png)

An interesting part of this result is that the groups differed in their **average life expectancy** even though life expectancy wasn't used to assign them. The PCA scatter plot shows how the two clusters compare in two dimensions, including some overlap between them. The cluster labels are not official classifications.

## Dimensional analysis (PCA)

I standardized the predictors and fitted PCA using the training data. The first principal component captured about **60.0%** of the standardized feature variation and the second **20.5%**. Together, the two components retained about **80.4%**. The first component was strongly related to GDP, water access, and vaccination coverage; the second mainly reflected healthcare expenditure. See [advanced_analysis.ipynb](advanced_analysis.ipynb) for the loadings table and PCA plots.

Reducing the predictors to two components made visualizations simpler, but did not improve predictive accuracy: validation MAE with two PCs was **3.084 years**, compared with **2.918** using all four original features in linear regression.

## Unusual observations

An Isolation Forest fitted on standardized training predictors flagged **18 of 375 validation observations**. Examples included Central African Republic (2017), Papua New Guinea (2017), and Ukraine (2016). I also investigated **large prediction residuals**; for example, Naoero (2016) had an actual life expectancy around 61 years while the simple linear model predicted around 75.

These records may reflect unusual combinations of indicators, omitted factors, or possible source issues. Flagging something as anomalous does **not** automatically mean it is incorrect. See the anomaly tables and residual plot in [advanced_analysis.ipynb](advanced_analysis.ipynb).
