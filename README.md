# Ames Housing — House Price Prediction

## Overview

This project focuses on predicting residential property prices using the Ames Housing dataset.

The main goal is to build and evaluate a regularized regression model using **ElasticNet** and Scikit-learn. Hyperparameter optimization is performed using GridSearchCV with 5-fold cross-validation.

## Technologies

- Python
- NumPy
- Pandas
- Matplotlib
- Seaborn
- Scikit-learn
- Jupyter Notebook

## Project Workflow

1. **Data Loading and Exploration**
   - Load the Ames Housing dataset.
   - Explore dataset structure and features.

2. **Feature and Target Separation**
   - Features: all columns except `SalePrice`.
   - Target: `SalePrice`.

3. **Train-Test Split**
   - Training set: 90%.
   - Testing set: 10%.
   - Random state: 101.

4. **Feature Scaling**
   - Apply StandardScaler to normalize numerical features.

5. **Model Training**
   - Use ElasticNet regression.
   - Optimize `alpha` and `l1_ratio` hyperparameters.

6. **Hyperparameter Optimization**
   - GridSearchCV.
   - 5-fold cross-validation.
   - Negative Mean Squared Error as the scoring metric.
   - 42 hyperparameter combinations.

7. **Model Evaluation**
   - Evaluate predictions on the test dataset.
   - Calculate MAE and RMSE.

## Results

Best hyperparameters:

| Parameter | Value |
|---|---:|
| alpha | 100 |
| l1_ratio | 1.0 |

Model performance on the test set:

| Metric | Result |
|---|---:|
| MAE | $14,195.35 |
| RMSE | $20,558.51 |

## Installation

Clone the repository:

```bash
git clone https://github.com/YOUR_USERNAME/linear-regression-ames-housing.git
cd linear-regression-ames-housing
```

Install dependencies:

```bash
pip install numpy pandas matplotlib seaborn scikit-learn jupyter
```

## Dataset

The project uses the `AMES_Final_DF.csv` dataset.

Place the dataset in the `DATA/` directory:

```text
DATA/
└── AMES_Final_DF.csv
```

The dataset is not included in this repository.

## How to Run

Start Jupyter Notebook:

```bash
jupyter notebook
```

Open the notebook:

`notebooks/03-Linear-Regression-Project-Exercise-Solutions.ipynb`

Run the cells sequentially.

## Key Concepts

- Linear Regression
- ElasticNet Regularization
- Feature Scaling
- Train-Test Split
- Cross-Validation
- GridSearchCV
- Model Evaluation
- MAE and RMSE

---

**Project type:** Machine Learning / Supervised Learning  
**Task:** Regression  
**Model:** ElasticNet
