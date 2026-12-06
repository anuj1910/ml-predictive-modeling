# Machine Learning & Predictive Modeling Portfolio

A collection of three end-to-end supervised machine learning projects built in Python and Jupyter Notebook, covering both **classification** and **regression** workflows on real-world tabular datasets.

## Projects Overview

| Project | Notebook | Dataset | Problem Type | Best Model | Key Metric |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Heart Disease Prediction** | `Heart.ipynb` | `heart.csv` | Binary Classification | `[e.g., Random Forest]` | `[e.g., 88% Accuracy]` |
| **Insurance Cost Estimation** | `insurance.ipynb` | `insurance.csv` | Regression | `[e.g., Gradient Boosting]` | `[e.g., 0.86 R²]` |
| **Used Car Price Prediction** | `ford.ipynb` | `ford.csv` | Regression | `[e.g., XGBoost]` | `[e.g., 0.92 R²]` |

## Repository Structure

```text
ml-predictive-modeling/
├── Heart.ipynb        # Heart disease classification pipeline
├── heart.csv          # Heart disease dataset
├── insurance.ipynb    # Medical insurance cost regression pipeline
├── insurance.csv      # Insurance dataset
├── ford.ipynb         # Used Ford vehicle price prediction pipeline
├── ford.csv           # Ford vehicle listings dataset
├── .gitignore
└── README.md
```

## Workflow Covered

1. **Exploratory Data Analysis (EDA):** Distribution checks, correlation heatmaps, and target-variable analysis.
2. **Data Preprocessing:** Missing value handling, duplicate removal, one-hot/label encoding, and feature scaling.
3. **Modeling & Evaluation:** Train-test splitting, baseline vs. tuned model comparison, and evaluation using accuracy/F1/ROC-AUC (classification) and R²/MAE/RMSE (regression).

## Tech Stack

- **Language:** Python 3
- **Environment:** Jupyter Notebook / Anaconda
- **Libraries:** Pandas, NumPy, Scikit-Learn, Matplotlib, Seaborn *(update if you used XGBoost, LightGBM, etc.)*

## How to Run Locally

1. **Clone the repository:**
   ```bash
   git clone https://github.com/anuj1910/ml-predictive-modeling.git
   cd ml-predictive-modeling
   ```

2. **Install dependencies:**
   ```bash
   pip install jupyter pandas numpy scikit-learn matplotlib seaborn
   ```

3. **Launch Jupyter Notebook:**
   ```bash
   jupyter notebook
   ```

4. Open any `.ipynb` file and run all cells.
