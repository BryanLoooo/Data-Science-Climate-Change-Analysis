# 🌍 Climate Change Analysis — CO₂ Emission Trends (Data Science Project)

This project applies **data science techniques** to analyze and predict **global carbon emissions** using the *Global Carbon Atlas* dataset. It demonstrates the power of Python in understanding emission trends, identifying high-emitting countries, and supporting climate policy decisions.

---

## 🎯 Project Objective

To analyze historical CO₂ emission data, identify patterns, and build predictive models that forecast future emission trends.  
The goal is to support sustainable development by uncovering insights that guide global carbon mitigation strategies.

---

## 🧠 Key Features

| Category | Description |
|-----------|--------------|
| **Data Source** | [Global Carbon Atlas](https://globalcarbonatlas.org/emissions/carbon-emissions/) |
| **Dataset Size** | 66 years × 221 countries |
| **Tech Stack** | Python, Pandas, NumPy, Matplotlib, Seaborn, Scikit-learn |
| **Core Focus** | CO₂ trend analysis, regional comparisons, predictive modeling |
| **Machine Learning** | Linear Regression & Random Forest Regressor |
| **Performance Metrics** | MAE: 143.7 · MSE: 28,672.9 · R²: 0.96 |
| **Data Cleaning** | Removal of NaNs, duplicates, and invalid entries |
| **Visualization** | Line charts, stacked area graphs, heatmaps, skewness–kurtosis plots |

---

## 🧩 Methodology

1. **Data Preprocessing**
   - Verified file path, handled NaN and duplicate values.
   - Replaced ambiguous column headers (e.g., “Unnamed: 0” → “Year”).
   - Removed countries with excessive missing data (e.g., Cayman Islands, Western Sahara).

2. **Exploratory Data Analysis (EDA)**
   - Computed mean, median, skewness, and kurtosis of emissions.
   - Identified top emitters (USA, China, Russia, Japan, India).
   - Visualized emission trends using line and stacked area charts.

3. **Statistical Modeling**
   - Built a **Random Forest Regressor** to predict emissions.
   - Achieved strong model performance with **R² = 0.9683**.
   - Residual and predicted vs. actual plots validated model accuracy.

4. **Feature Engineering**
   - Created features such as cumulative emissions and growth rate.
   - Applied **scaling and log transformations** for normalization.
   - Encoded regional groupings for pattern-based learning.

5. **Visualization Insights**
   - **Heatmaps** reveal correlations between countries’ emission trends.
   - **Skewness–Kurtosis charts** identify asymmetric and heavy-tailed data distributions.
   - **Scatter plots** compare skewness vs. kurtosis for anomaly detection.

---

## 📊 Sample Output

**Top 5 Carbon Emitters:**
| Country | Mean (MtCO₂) | Skewness | Kurtosis |
|----------|---------------|-----------|-----------|
| USA | 4931.08 | -0.84 | 0.37 |
| China | 4184.82 | 0.85 | -0.71 |
| Russia | 1700.82 | 0.17 | 0.13 |
| Japan | 988.12 | -1.14 | 0.54 |
| India | 939.83 | 1.02 | -0.11 |

---

## ⚙️ How to Run

1. Clone the repository  
   ```bash
   git clone https://github.com/BryanLoooo/Data-Science-Climate-Change-Analysis.git
   cd ClimateChangeAnalysis
