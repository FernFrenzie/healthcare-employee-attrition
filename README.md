## ISOM 835 Final Project – Historical Classification of Healthcare Employee Attrition
# healthcare-employee-attrition
**ISOM 835 – Final Project**

**Team:** Chelsea Mower and Jules Ditri

**Suffolk University | Fall 2026**
## Project Overview

**This project examines historical employee attrition patterns using machine learning. Using a synthetic healthcare-relabeled employee dataset, we explored whether employee and workplace characteristics could distinguish employees with recorded attrition outcomes from those who remained with the organization.**

**Our analysis focuses on historical classification rather than predicting future employee departures. We compare classification models, evaluate model performance, examine individual predictions using SHAP, and investigate differences in classification errors across employee groups.**

## Project Objectives

**Examine employee and workplace characteristics associated with recorded attrition outcomes.**

**Compare Logistic Regression and Gradient Boosting classification models.**

**Evaluate model performance using accuracy, precision, recall, F1-score, ROC-AUC, and PR-AUC.**

**Interpret individual model classifications using SHAP.**

**Examine classification errors across departments, age groups, and overtime categories.**

**Identify limitations and considerations for applying these findings to real healthcare workforce analysis.**

## Dataset

**Source: Kaggle – Employee Attrition for Healthcare**
**Dataset: watson_healthcare_modified.csv**
**Original contributor: jpmiller**

**The dataset contains 1,676 employee records and 35 original columns. Approximately 11.87% of records indicate attrition, while 88.13% indicate employees remained.**

**Important limitation: The dataset is synthetic and healthcare-relabeled. It does not represent actual hospital employee records. It is also cross-sectional rather than longitudinal, limiting our ability to establish when employee characteristics were recorded relative to departure.**

## Tools and Methods

**Python**

**Google Colab**

**Pandas and NumPy**

**Scikit-learn**

**Matplotlib and Seaborn**

**SHAP**

**Our analysis includes data cleaning, a stratified train-test split, preprocessing pipelines, baseline classification, model comparison, hyperparameter tuning, calibration assessment, SHAP interpretation, and subgroup error analysis.**

##  Project Files

**Notebook: ISOM835FinalProject.ipynb**

**Decision Memo: Final_Project_Memo.pdf**

**Visualizations: See the visualizations/ folder.**

## Limitations

** This project uses synthetic, cross-sectional data and focuses on historical classification. The analysis does not establish causation or demonstrate that the model can predict future employee departures. Subgroup results should be interpreted cautiously because some groups contain relatively few attrition cases. Additional validation using real, longitudinal healthcare workforce data would be necessary before drawing operational conclusions.**

## AI Use Disclosure

** ChatGPT was used to assist with aspects of project development, including troubleshooting code and GitHub creation. The project team reviewed the analysis and outputs.**

## Notebook Access

[Open the Google Colab Notebook](https://colab.research.google.com/drive/1B7bd1Wxju-ACf7yGMLFU93wPjeLCr6i1)
