# Volve Oilfield Data Engineering & Machine Learning Pipeline

An end-to-end data engineering and machine learning project built around the public Equinor Volve oilfield production dataset. The environment uses Docker Compose to run a PostgreSQL database and a JupyterLab container, ingests and cleans multi-well production records with Python and SQLAlchemy, and performs daily oil production forecasting and monthly well production clustering.

## Tech Stack
* **Environment & Database:** Docker Compose, PostgreSQL, SQLAlchemy, psycopg2
* **Data Analysis:** Python, JupyterLab, Pandas, NumPy, Matplotlib, Seaborn
* **Machine Learning:** Scikit-Learn (Linear Regression, Random Forest, K-Means, Hierarchical Clustering), XGBoost

## Results Summary

### Daily Oil Production Forecasting
Input features were shifted forward by 1 day (`_PREV`) so models predict daily oil volume (`BORE_OIL_VOL`) strictly from prior-day sensor and production values on a chronological 80/20 train/test split:

| Model | MAE (Sm3/day) | R2 |
| :--- | :---: | :---: |
| Persistence Baseline (Yesterday = Today) | 21.53 | 0.95 |
| Random Forest Regressor | 55.39 | 0.89 |
| XGBoost Regressor | 62.13 | 0.88 |
| Linear Regression | 83.75 | 0.78 |

### Monthly Well Clustering
Monthly production features (`BORE_OIL_VOL`, `BORE_GAS_VOL`, `BORE_WAT_VOL`, `ON_STREAM_HRS`) were scaled with `StandardScaler` to segment well operating regimes (`k = 3`):
* **K-Means Silhouette Score:** 0.4969
* **Hierarchical Clustering Silhouette Score:** 0.4608

## Project Structure
```text
├── docker-compose.yml                       # PostgreSQL and JupyterLab container setup
├── notebooks/
│   ├── volve_database_setup.ipynb           # Data ingestion, EDA, forecasting, and clustering
│   ├── oil_volume_outliers.png              # Distribution and outlier plots
│   ├── ml_evaluation_plots.png              # Feature importance and actual vs. predicted plots
│   ├── correlation_matrix.png               # Correlation matrix
│   ├── hierarchical_clustering_results.png  # Monthly production cluster visualization (hierarchical)
│   └── kmeans_clustering_results.png        # Monthly production cluster visualization (kmeans)
└── README.md
```

# License
All rights reserved.  
This code is provided for viewing purposes only. Do not copy, reuse, or redistribute without explicit permission from the author.

# Author
Rawan Ali
