# CHEM 277A – Project II: Breast Cancer Survival Classification

## Project Overview

This project investigates the application of ML methods to predict recorded breast cancer survival status using clinical and tumor-related features from the METABRIC dataset. We evaluate and compare three classification algorithms, examining the effects of preprocessing, regularization, and hyperparameter tuning on model performance.

## Dataset

The Molecular Taxonomy of Breast Cancer International Consortium (METABRIC) dataset contains clinical and molecular information from breast cancer patients. Nine clinical and tumor-related features were selected for this classification task.

## Methods

- Exploratory data analysis and visualization
- Data preprocessing, categorical encoding, and feature scaling
- Logistic Regression with L1, L2, and Elastic Net regularization
- Support Vector Machine (SVM)
- Gaussian Naive Bayes
- Hyperparameter tuning and model performance evaluation
- Overall comparison of baseline and modified models

## Results

| Classification Method | Baseline Accuracy | Modified Accuracy |
|---|---:|---:|
| Logistic Regression | 65.01% | 65.29% |
| Support Vector Machine | 65.01% | 64.19% |
| Gaussian Naive Bayes | 59.78% | 65.84% |

Gaussian Naive Bayes achieved the highest observed test accuracy and demonstrated the largest improvement following model modifications.

## Installation and Usage

Clone the repository:

```bash
git clone https://github.com/paulosberk/CHEM277A-Project-II.git
cd CHEM277A-Project-II
```

Install the required Python libraries:

```bash
pip install numpy pandas matplotlib seaborn scikit-learn jupyter
```

Open `notebooks/ProjectII.ipynb` using Jupyter Notebook or VS Code and run all cells sequentially to reproduce the analysis.

## Contributors

- Christian Paulos
- Sia Puri
- Shruthi Khanna

## Course

CHEM 277A — University of California, Berkeley  
Fall 2026
