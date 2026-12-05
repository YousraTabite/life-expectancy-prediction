# CONCLUSIONS — What I learned

[Project Overview](README.md) · [Raw Data](RAW_DATA.md) · [Data Exploration](DATA.md) · [Technical Analysis](ANALYSIS.md) · [Conclusions](CONCLUSIONS.md)

## The main story

My project began with a fairly simple question: could GDP and healthcare information help predict a country's life expectancy? The first interesting result was that the relationship between GDP and life expectancy was not a straight line. Using log GDP made the linear regression model much more accurate, even before I added the other predictors. When I added water access, healthcare expenditure, and vaccination coverage, the model improved again. This showed me that **combining different types of information is more useful than depending on GDP alone**.

The clustering work added another perspective. K-Means found two groups with different economic and healthcare profiles, and the groups also had very different average life expectancies. Since I did not give the model life expectancy when creating the clusters, this suggests that the predictor patterns contain useful information about the target. The cluster-only prediction was still worse than the proper regression models, so clustering helped me understand the data more than it helped me produce the most accurate estimate. See [DATA.md](DATA.md) and [advanced_analysis.ipynb](advanced_analysis.ipynb).

## Best predictive results

The biggest improvement came from Random Forest. Its final test MAE was **2.069 years** and its test R² was **0.869**, compared with **2.892 years** and **0.771** for my earlier linear regression. The final Random Forest classifier correctly assigned **81.5%** of test observations to Low, Medium, or High life expectancy, compared with **79.6%** for my earlier SVM. Model comparisons and technical details are documented in [ANALYSIS.md](ANALYSIS.md).

I expected the neural networks to do especially well, but Random Forest performed better using the settings I tried. That was useful to learn: the more advanced-sounding method isn't always the best choice for a particular dataset.

## Why the anomalies matter

Some countries had combinations of indicators that differed from most other observations, and several had much larger prediction errors than average. For example, the simple linear model overpredicted life expectancy for Naoero in 2016 by about 14 years. These exceptions matter because they remind me that a model built from only four features cannot capture every influence on population health. I did not delete unusual records just because they were hard to predict. See the anomaly analysis in [advanced_analysis.ipynb](advanced_analysis.ipynb).

## How I would extend the project

I would like to add additional predictors, such as education, disease burden, demographics, or measures of conflict, if suitable historical data are available. I would also test newer years and evaluate countries that the model has never seen. This would tell me more about how well the models generalize instead of only predicting later years for many of the same countries.

## Final takeaway

I learned how much data preparation, feature representation, model selection, and careful evaluation affect prediction quality. **Economic and healthcare indicators were useful for estimating life expectancy, but they were not the whole story.** The results are predictive associations; they do not prove that any single policy or indicator causes a specific change in life expectancy. Also, these models estimate life expectancy using same-year information, so they should not be described as long-range forecasts.
