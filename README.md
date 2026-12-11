# Diabetes Detection Models

This repository contains two project folders:

- **Ourproject/** — BRFSS diabetes indicator EDA and preprocessing, plus one notebook comparing Logistic Regression, the paper ANN, and our class-weighted ANN across three seeds.
- **PapersProject/** — preprocessing and model notebooks for the paper's Pima Indians Diabetes experiment.

## Datasets and research paper

Datasets are not included in this repository. Download them

- Ourproject dataset: [Diabetes Health Indicators (BRFSS 2015)](https://www.kaggle.com/datasets/alexteboul/diabetes-health-indicators-dataset). there are 3 files download the last one that's called brfsss binary.The preprocessing notebook expects it inside Ourproject/. no folder
- PapersProject dataset: [Pima Indians Diabetes Dataset](https://www.kaggle.com/datasets/kumargh/pimaindiansdiabetescsv). The preprocessing notebook expects it at this path: PapersProject/Dataset/.
- Research paper: [Wiley paper, DOI 10.1155/2022/3078025](https://onlinelibrary.wiley.com/doi/10.1155/2022/3078025).

## Preprocessing note

The preprocessing in `PapersProject/` follows the paper's described approach, without smote. u will need to install the dataset

Our preprocessing is different than that of the paper we did our own preprocessing because our dataset was way bigger 200k rows
