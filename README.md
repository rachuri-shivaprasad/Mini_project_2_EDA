# Airbnb Price Prediction & Exploratory Data Analysis (EDA)

**Mini Project 2** — Exploratory Data Analysis, data preprocessing, outlier handling, feature engineering, and baseline Linear Regression modeling on the **New York City Airbnb Open Data (`AB_NYC_2019`)** dataset using Python.

## Project Overview

This project analyzes NYC Airbnb listings to understand pricing patterns, clean noisy records, prepare categorical and numerical features for modeling, and build a Linear Regression model to predict listing prices.

## Repository Contents

* `Rachuri_Shiva_Prasad_project_2.ipynb` — Complete Jupyter/Colab notebook containing data loading, cleaning, visualizations, encoding, model training, and evaluation.
* `Airbnb_Price_Prediction_Summary_Ra...` — Project summary report.

## Dataset Summary

* **Source file:** `AB_NYC_2019.csv.zip`
* **Original shape:** `48,895` rows × `16` columns
* **Cleaned shape:** `46,417` rows × `11` columns (before one-hot encoding)
* **Encoded shape:** `46,417` rows × `14` columns (after one-hot encoding)
* **Key features:** `neighbourhood_group`, `latitude`, `longitude`, `room_type`, `price` (target), `minimum_nights`, `number_of_reviews`, `reviews_per_month`, `calculated_host_listings_count`, `availability_365`

## Workflow & Methodology

1. **Data Exploration:** Inspected dataset structure (`head()`, `tail()`, `shape`, `info()`, `dtypes`), checked for duplicate rows (`0` found), and calculated missing value percentages.
2. **Handling Missing Values & Unnecessary Columns:**
   * Imputed missing values in `name` (`16`) and `host_name` (`21`) using the mode.
   * Dropped `last_review` (`10,052` missing values / `~20.56%`).
   * Imputed missing values in `reviews_per_month` (`10,052` missing / `~20.56%`) using the median.
   * Dropped identifier and free-text columns: `id`, `name`, `host_id`, `host_name`.
3. **Outlier Detection & Removal:**
   * Visualized outliers in `price` and `minimum_nights` using boxplots.
   * Filtered out extreme outliers by keeping listings with `price <= 95th percentile` (`$355.0`) and `minimum_nights < 365`.
   * Removed `2,478` outlier rows (`48,895` → `46,417`).
4. **Feature Encoding:**
   * Dropped the high-cardinality `neighbourhood` column (`219` unique categories).
   * Applied one-hot encoding (`pd.get_dummies(..., drop_first=True)`) to `neighbourhood_group` (`5` categories) and `room_type` (`3` categories).
5. **Model Training:**
   * Split the dataset into `80%` training (`37,133` rows) and `20%` testing (`9,284` rows) sets using `random_state=35`.
   * Trained a **Linear Regression** model using `scikit-learn`.

## Model Evaluation Results

| Metric | Value |
| :--- | :--- |
| **R² Score** | `0.4659` |
| **Mean Absolute Error (MAE)** | `38.28` |
| **Mean Squared Error (MSE)** | `2758.50` |
| **Root Mean Squared Error (RMSE)** | `52.52` |

The notebook also includes an **Actual vs. Predicted Prices** scatter plot with a reference line to visually evaluate prediction accuracy.

## Tech Stack

* **Python 3**
* **Pandas & NumPy** — Data manipulation and numerical computing
* **Matplotlib & Seaborn** — Data visualization (boxplots, scatter plots)
* **Scikit-learn** — Train/test split, Linear Regression, and evaluation metrics
* **Google Colab / Jupyter Notebook**

## How to Run

1. Clone this repository:
   ```bash
   git clone [https://github.com/rachuri-shivaprasad/Mini_project_2_EDA.git](https://github.com/rachuri-shivaprasad/Mini_project_2_EDA.git)
