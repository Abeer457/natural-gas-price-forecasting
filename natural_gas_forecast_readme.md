# Natural Gas Price Forecasting Project

## 📌 Problem Statement
The goal of this project is to build a forecasting model for monthly natural gas prices using both historical and forward-curve data. The organization currently captures a **monthly snapshot** of forward natural gas prices from a market data provider, covering approximately **18 months into the future**. This data is then integrated with historical end-of-month settlement prices.

You were tasked with:
- Understanding how the data is sourced and structured
- Cleaning and preparing the combined time‑series dataset
- Exploring trends, seasonality, and correlations
- Building a regression-based forecasting model using historical + seasonal features
- Generating future predictions
- Visualizing historical and forecasted price paths
- Delivering a reproducible Jupyter Notebook containing your complete workflow

This repository contains the full implementation of this workflow.

---

## 📂 Contents of the Repository
- **Natural_Gas_Forecasting.ipynb** – Complete notebook: data prep, EDA, modelling, forecasting, and plots
- **data/** – Raw and cleaned versions of your CSV files (if included)
- **README.md** – This documentation
- **images/** – Optional folder for plots exported from the notebook

---

## 🧠 Approach Summary
1. **Data Import:** Load historical spot prices and forward-curve snapshots.
2. **Cleaning:** Convert dates, align month-ends, fill gaps, and merge into a single time index.
3. **Feature Engineering:**
   - Time index (days since start)
   - Month number (to capture seasonality)
4. **Modeling:** Train a linear regression model with seasonal effects.
5. **Forecasting:** Use the model to predict prices for selected future dates.
6. **Visualization:** Plot historical + predicted values to understand trends.

---

## 🚀 How to Run the Notebook
1. Clone the repository:
   ```bash
   git clone https://github.com/YOUR_USERNAME/YOUR_REPO_NAME.git
   ```
2. Navigate into the folder:
   ```bash
   cd YOUR_REPO_NAME
   ```
3. Open Jupyter Notebook:
   ```bash
   jupyter notebook
   ```
4. Run **Natural_Gas_Forecasting.ipynb** from start to finish.

---

## 🧾 Requirements
```
pandas
numpy
matplotlib
scikit-learn
```
You can install them with:
```bash
pip install -r requirements.txt
```

---

## 📈 Results
- The model successfully fits historical data using linear + seasonal components.
- Predicted future prices are generated using a custom `estimate_price()` function.
- A future 12‑month forecast is produced.

---

## 📬 Contact
For questions or improvements: open an **Issue** or submit a **Pull Request**.

