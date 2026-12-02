# Retail Analysis with Walmart Data

Exploratory data analysis (EDA), holiday/seasonal sales analysis, and demand forecasting for **45 Walmart stores** using historical weekly sales data (`2010-02-05` to `2012-11-01`).

## Project Files

- `Retail_Analysis_with_Walmart_Data.ipynb` — Jupyter Notebook containing data preparation, exploratory visualizations, statistical analysis, and predictive modeling.
- `Walmart_Store_sales.csv` — Historical sales dataset (6,435 records across 45 stores).

## Dataset Features

| Column | Description |
| --- | --- |
| `Store` | Store number (1–45) |
| `Date` | Week of sales (`DD-MM-YYYY`) |
| `Weekly_Sales` | Weekly sales for the given store |
| `Holiday_Flag` | Holiday week indicator (`1` = Holiday week, `0` = Non-holiday week) |
| `Temperature` | Temperature on the day of sale |
| `Fuel_Price` | Cost of fuel in the region |
| `CPI` | Prevailing consumer price index |
| `Unemployment` | Prevailing unemployment rate |

## Key Analysis Questions

1. **Minimum & Maximum Store Sales:** Identify which stores achieved the lowest and highest total sales.
2. **Sales Volatility:** Find the store with the highest standard deviation and compute the coefficient of variation (`std / mean`) across stores.
3. **Q3 2012 Quarterly Growth:** Calculate store-level quarterly growth rates from Q2 2012 to Q3 2012.
4. **Holiday Impact Analysis:** Compare Super Bowl, Labour Day, Thanksgiving, and Christmas sales against mean non-holiday weekly sales.
5. **Monthly & Semester Trends:** Visualize and tabulate monthly and half-year (`H1` / `H2`) sales across 2010–2012.
6. **Demand Forecasting:** Filter outliers and compare `LinearRegression` and `RandomForestRegressor` models on an 80/20 train/test split using `R2`, `MAE`, `MSE`, and `RMSE`.

## Tech Stack

- **Python 3**
- **Data Manipulation:** `pandas`, `numpy`
- **Visualization:** `matplotlib`, `seaborn`
- **Machine Learning:** `scikit-learn` (`LinearRegression`, `RandomForestRegressor`)

## Getting Started

1. Clone the repository:
   ```bash
   git clone https://github.com/Souravsingh1605/retail-analysis-walmart.git
   cd retail-analysis-walmart
   ```
2. Install dependencies:
   ```bash
   pip install pandas numpy matplotlib seaborn scikit-learn jupyter
   ```
3. Launch Jupyter Notebook and open `Retail_Analysis_with_Walmart_Data.ipynb`:
   ```bash
   jupyter notebook Retail_Analysis_with_Walmart_Data.ipynb
   ```
