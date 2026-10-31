# Explainable Machine Learning for Heart Disease Risk Prediction

This repository contains the code for my MTM4991 Multidisciplinary Design Project
at Yıldız Technical University, Department of Mathematical Engineering.

## Aim

The aim of this project is to predict heart disease risk with explainable machine
learning models. Logistic regression, Random Forest and gradient boosting models are
trained on the BRFSS 2022 dataset. Three class imbalance strategies (no correction,
class weighting and random undersampling) are compared in terms of discrimination and
calibration. The best model is interpreted with SHAP, and the results are presented
in a web application.

Since BRFSS is a cross-sectional survey, the models estimate the probability of
having had a heart attack (a diagnostic risk model).

## Data

- Source: CDC Behavioral Risk Factor Surveillance System (BRFSS) 2022
- Version used: [Indicators of Heart Disease (2022 UPDATE)](https://www.kaggle.com/datasets/kamilpytlak/personal-key-indicators-of-heart-disease)
  by Kamil Pytlak on Kaggle (CC0), file `heart_2022_with_nans.csv`
- Target: `HadHeartAttack` (self-reported)

The data files are not included in this repository. Download the file from Kaggle
and place it in the project folder.

## Project structure

| File | Description |
|---|---|
| `01_eda.ipynb` | Exploratory data analysis |
| `02_preprocessing.ipynb` | Removing rows with missing target, removing unrelated variables, train/test split, recovering missing BMI from height and weight |

More notebooks (modeling, evaluation, SHAP) and the web application will be added.

## Requirements