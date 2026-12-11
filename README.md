# Diabetes Detection Models

This repository contains two project folders:

- **Ourproject/** — BRFSS diabetes indicator EDA and preprocessing, plus one notebook comparing Logistic Regression, the paper ANN, and our class-weighted ANN across three seeds. The original separate model notebooks are preserved under `Ourproject/archive/`.
- **PapersProject/** — preprocessing and model notebooks for the paper-based Pima Indians Diabetes experiment.

## Datasets and research paper

Datasets are not included in this repository. Download them from their sources and place them in the local folders expected by the notebooks.

- Ourproject dataset: [Diabetes Health Indicators (BRFSS 2015)](https://www.kaggle.com/datasets/alexteboul/diabetes-health-indicators-dataset). The preprocessing notebook expects `diabetes_binary_health_indicators_BRFSS2015.csv` inside `Ourproject/`.
- PapersProject dataset: [Pima Indians Diabetes Dataset](https://www.kaggle.com/datasets/kumargh/pimaindiansdiabetescsv). The preprocessing notebook expects the CSV under `PapersProject/Dataset/`.
- Research paper: [Wiley paper, DOI 10.1155/2022/3078025](https://onlinelibrary.wiley.com/doi/10.1155/2022/3078025).

## Preprocessing note

The preprocessing in `PapersProject/` follows the paper's described approach, with SMOTE omitted. The repository does not include downloaded raw datasets or generated train, validation, or test CSV files; run the preprocessing notebook locally to create the required files.

## Running the notebooks

Open the relevant notebook from the repository and run its cells in order. Run the preprocessing notebook for that project first. `Ourproject/three_model_comparison.ipynb` expects the generated files in `Ourproject/processed_data/`; the PapersProject model notebook expects them in `PapersProject/preprocessed_data/`.
