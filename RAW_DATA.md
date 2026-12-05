# RAW_DATA — Sources and collection

[Project Overview](README.md) · [Raw Data](RAW_DATA.md) · [Data Exploration](DATA.md) · [Technical Analysis](ANALYSIS.md) · [Conclusions](CONCLUSIONS.md)

## Where I obtained the data

I used the [World Bank's World Development Indicators](https://data.worldbank.org/) through its [public API](https://api.worldbank.org/v2/). The data include 2010–2019 country-year observations. The data are distributed through the World Bank; individual health series may originate in other institutions, so the World Bank indicator pages are the direct citation for each variable used here.

| Data field in project | Indicator | Source |
|---|---|---|
| `Life_Expectancy` | Life expectancy at birth, total (years) | [SP.DYN.LE00.IN](https://data.worldbank.org/indicator/SP.DYN.LE00.IN) |
| `GDP_Per_Capita` | GDP per capita (current US$) | [NY.GDP.PCAP.CD](https://data.worldbank.org/indicator/NY.GDP.PCAP.CD) |
| `Health_Expenditure` | Current health expenditure (% of GDP) | [SH.XPD.CHEX.GD.ZS](https://data.worldbank.org/indicator/SH.XPD.CHEX.GD.ZS) |
| `Water_Access` | People using at least basic drinking water services (% of population) | [SH.H2O.BASW.ZS](https://data.worldbank.org/indicator/SH.H2O.BASW.ZS) |
| `Vaccination_Coverage` | Immunization, DPT (% of children ages 12–23 months) | [SH.IMM.IDPT](https://data.worldbank.org/indicator/SH.IMM.IDPT) |

## How I retrieved and prepared the raw data

The [initial_exploration.ipynb notebook](initial_exploration.ipynb) contains annotated Python code that calls the World Bank API, loads the JSON response into pandas, and joins the indicators by country code and year. I excluded non-country regional aggregates, checked duplicates and missing values, and then retained complete rows for the four predictors and the target.

The consolidated dataset originally had **2,170 country-year rows** after aggregate filtering. Removing rows with missing required values left **1,869 rows** and eight columns, covering **2010–2019**. I did not invent or fill missing numeric values. The cleaned file is available in the repository as [cleaned_life_expectancy.csv](cleaned_life_expectancy.csv), which is about 144 KB and within the class repository limit.

The main project uses the consolidated cleaned file to reproduce the regression, classification, and advanced analyses. The original API responses were not committed as separate raw files. The notebook serves as the documentation for the collection process. Re-running the original API calls may retrieve revised values, since public datasets can be updated.

## Data limitations

Each row describes a **country in a particular year**, not an individual person. Some countries recur across several years, so rows are not independent. These indicators are not a complete description of health conditions; they omit many influences such as conflict, disease burden, demographics, and health system quality. The models predict life expectancy using indicators measured in the same year; they are **not forecasts years in advance**.
