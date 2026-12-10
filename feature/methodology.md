# Methodology

## Research Objective

The study investigates the association between large-scale atmospheric weather patterns and annual tea yield variability in northern Iran during 1961–2023.

## 1. Climate Data Processing

ERA5 climate reanalysis data are used to characterize meteorological conditions during the April–October tea-growing season.

Agricultural production and yield statistics are obtained from FAOSTAT.

## 2. Weather Pattern Classification

MiniBatch K-Means clustering is employed to identify 30 distinct atmospheric weather patterns.

The resulting clusters represent recurring atmospheric conditions during the growing season.

## 3. Statistical Analysis

Spearman rank correlation is used to investigate relationships between meteorological variables and tea yield.

Weather pattern frequencies are also examined across different yield categories.

## 4. Weather Pattern Index

A composite Weather Pattern Index (WP Index) is developed to quantify the balance between favorable and unfavorable atmospheric patterns.

## 5. Machine Learning

Multiple machine learning approaches are investigated, including:

- Support Vector Regression (SVR)
- Support Vector Machine (SVM)
- Random Forest
- Decision Tree
- K-Nearest Neighbors (KNN)

The models are evaluated to investigate their ability to identify relationships between atmospheric conditions and tea yield variability.

## 6. Evaluation

The classification experiments achieved a mean accuracy of 61.9% using Support Vector Machine (SVM).
