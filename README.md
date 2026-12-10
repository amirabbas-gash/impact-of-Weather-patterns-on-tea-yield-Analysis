# The Impact of Large-Scale Weather Patterns on Annual Tea Yield Variability in Northern Iran (1961–2023)

## Project Overview

This project explores the relationship between large-scale atmospheric patterns and interannual tea yield variability in northern Iran, with a particular focus on the tea-producing regions of Gilan and Mazandaran.

By integrating ERA5 climate reanalysis data with FAOSTAT agricultural statistics, the study employs machine learning, statistical analysis, and weather pattern classification to investigate how variations in atmospheric conditions influence annual tea productivity.

The primary objective is to identify weather patterns associated with favorable and unfavorable growing conditions and develop a composite **Weather Pattern Index (WP Index)** to quantify their potential relationship with annual tea yield fluctuations.

## Methodology

The analytical framework consists of five main stages:

**1. Climate Data Acquisition & Preprocessing**
- ERA5 reanalysis data covering 1961–2023.
- Extraction of meteorological variables during the April–October tea-growing season.
- Integration with annual tea production and yield statistics from FAOSTAT.

**2. Weather Pattern Classification**
- Application of MiniBatch K-Means clustering.
- Identification of 30 distinct atmospheric patterns.
- Characterization of recurring weather conditions throughout the growing season.

**3. Statistical Analysis**
- Spearman rank correlation analysis to examine associations between meteorological variables and tea yield.
- Analysis of weather pattern frequencies across different yield categories.
- Identification of atmospheric patterns associated with relatively favorable and unfavorable yield conditions.

**4. Weather Pattern Index Development**
- Construction of a composite Weather Pattern Index (WP Index).
- Quantification of the balance between favorable and unfavorable weather patterns.
- Investigation of its relationship with annual tea yield variability.

**5. Machine Learning & Predictive Modeling**
- Implementation and evaluation of multiple machine learning algorithms:
  - Support Vector Regression (SVR)
  - Random Forest
  - Support Vector Machine (SVM)
  - Decision Tree
  - K-Nearest Neighbors (KNN)
- Comparative evaluation of classification and regression approaches.

## Key Findings

- Identified 30 recurring atmospheric patterns and investigated their associations with annual tea yield variability.
- Developed a composite WP Index to characterize the relative occurrence of favorable and unfavorable weather patterns.
- Achieved a mean classification accuracy of **61.9% using Support Vector Machine (SVM)**.
- Identified near-surface air temperature and dew point temperature as influential meteorological predictors.
- Demonstrated the potential of combining atmospheric pattern classification and machine learning for climate-informed agricultural analysis.

## Technologies & Tools

`Python` · `Scikit-learn` · `Pandas` · `NumPy` · `ERA5 Reanalysis` · `FAOSTAT` · `MiniBatch K-Means` · `Support Vector Machine` · `Random Forest` · `Statistical Analysis` · `Time Series Analysis` · `Climate Data Analytics`

## Research Focus

- Climate Variability & Agricultural Productivity
- Atmospheric Pattern Recognition
- Machine Learning for Agricultural Applications
- Climate Data Analytics
- Data-Driven Agricultural Forecasting

## Authors

- **M. Molavi-Arabshahi** — Corresponding Author
- **E. Shahabinezhad**
- **A. A. Gashtil**
- **R. Iranshahi**

## Data Sources

- [Copernicus Climate Data Store — ERA5](https://cds.climate.copernicus.eu/)
- [FAOSTAT — Food and Agriculture Organization of the United Nations](https://www.fao.org/faostat/)

---

*This repository documents the research framework for investigating climate-driven tea yield variability and supporting climate-resilient agricultural decision-making.*
