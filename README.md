# iris-dataset-r-analysis-
# Exploratory Data Analysis & Classification of the Iris Dataset in R

## Project Overview
This project performs an end-to-end exploratory data analysis (EDA), statistical summary, multi-dimensional data visualisation, and supervised machine learning classification on Fisher's classic **Iris dataset** using **R** and **R Markdown**.

The objective is to uncover morphological differences across three iris species (*Iris setosa*, *Iris versicolor*, and *Iris virginica*) and build a $k$-Nearest Neighbours ($k$-NN) classifier to accurately predict flower species from sepal and petal measurements.

---

## Key Objectives & Workflow
1. **Data Exploration & Statistical Profiling:** Inspected dataset dimensions, data types, and summary metrics (mean, median, and standard deviation) grouped by species.
2. **Data Visualisation:**
   - **Scatterplot Matrix (`GGally`):** Analysed pairwise feature correlations and class separability.
   - **Faceted Boxplots:** Compared intra-species variance and identified outliers across all four continuous features.
   - **Density Histograms:** Examined unimodal vs. bimodal feature distributions.
   - **Violin & Jitter Plot:** Visualised probability density alongside individual observations for petal length.
3. **Machine Learning ($k$-NN Classifier):**
   - Split data into **70% training** and **30% testing** sets using stratified sampling.
   - Trained a $k$-Nearest Neighbours ($k = 5$) classification model.
   - Evaluated performance using a Confusion Matrix and overall classification accuracy.

---

## Key Findings
- **Primary Discriminators:** Petal length and petal width exhibit the lowest overlap across species and serve as the strongest predictors for classification.
- **Linear Separability:** *Iris setosa* forms a distinct cluster completely separable from *versicolor* and *virginica*.
- **Model Performance:** The $k$-NN classifier achieved **>95% accuracy** on unseen test data, classifying *setosa* with 100% precision and minimal boundary overlap between *versicolor* and *virginica*.

---

## Tools & R Packages Used
- **Language & Reporting:** R, R Markdown (`rmarkdown`, `knitr`)
- **Data Manipulation & Visualisation:** `tidyverse` (`dplyr`, `tidyr`, `ggplot2`), `GGally`
- **Machine Learning & Evaluation:** `class`, `caret`

---

## Repository Structure
- `Iris_Analysis_Report.Rmd` — Complete reproducible R Markdown source code and narrative analysis.
- `Iris_Analysis_Report.html` — Compiled report containing formatted tables, visualisations, and model outputs.
