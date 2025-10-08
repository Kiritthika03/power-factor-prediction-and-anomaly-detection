# power-factor-prediction-and-anomaly-detection
📘 Project Overview

This project focuses on analyzing household energy consumption patterns to predict Power Factor efficiency and detect anomalies using machine learning. The objective is to identify inefficiencies in power usage and understand daily load behavior using real-world electrical data.

By leveraging both Random Forest Regression and LSTM, this project compares traditional and deep learning approaches to forecast energy efficiency and highlight abnormal energy patterns that may indicate reactive load issues.

🧾 Dataset

Source: Individual household electric power consumption dataset (UCI / Kaggle)

Duration: December 2006 – November 2010 (minute-level data)

Key Columns:

DateTime → Combined timestamp of readings

Global_active_power → Total active power (in kilowatts)

Global_reactive_power → Total reactive power (in kilowatts)

Voltage → Average voltage in volts

Global_intensity → Average current in amperes

Sub_metering_1/2/3 → Power consumption in specific sub-circuits

⚙️ Project Workflow
1️⃣ Data Preprocessing

Combined separate Date and Time columns into a single DateTime column.

Converted relevant columns from object to float type.

Extracted time-based features such as hour, day, and weekday.

Created a derived metric Power_fac using the relation between active and reactive power.

2️⃣ Efficiency Categorization

Defined efficiency labels based on Power Factor thresholds:

Efficient → PF ≥ 0.95

Normal → 0.85 ≤ PF < 0.95

Poor → PF < 0.85

3️⃣ Exploratory Data Analysis (EDA)

Visualized energy consumption patterns by hour and weekday.

Identified peak hours (8 AM and 9 PM) with reduced efficiency.

Observed late-night (2–3 AM) and afternoon (3–4 PM) dips in performance due to reactive load behavior.

4️⃣ Anomaly Detection

Applied multiple techniques to identify unusual readings:

Z-Score Method: Detected extreme deviations in Power Factor.

Isolation Forest: Unsupervised anomaly detection (approx. 1% anomalies found).

5️⃣ Model Building

Two models were implemented and compared:

Random Forest Regressor: Achieved R² = 0.9999, RMSE = 0.00017.

Accurately predicted Power Factor and captured non-linear dependencies.

LSTM Model: Achieved R² = 0.879, RMSE = 0.0677.

Captured temporal patterns but less effective due to limited long-term dependencies.

6️⃣ Insights

Most households maintained high efficiency (PF > 0.95).

Energy inefficiencies occurred mainly during peak load hours and low-voltage periods.

Random Forest outperformed LSTM due to strong feature relationships and limited time dependence in the dataset.

🧠 Key Learnings

Gained experience in feature engineering for energy datasets.

Applied machine learning and deep learning models for time-series data.

Compared model performance using RMSE, R², and visual analysis.

Developed understanding of Power Factor behavior, anomaly detection, and efficiency analysis in smart grids.

🧰 Tools & Libraries Used

Python: pandas, numpy, matplotlib, seaborn

Machine Learning: scikit-learn (Random Forest, Isolation Forest)

Visualization: seaborn, matplotlib

Environment: Google Colab / Jupyter Notebook

📈 Results Summary
Model	R² Score	RMSE	Notes
Random Forest Regressor	0.9999	0.00017	Highly accurate, best performer

🚀 Future Scope

Extend dataset to include weather or temperature data to study external impact.

Implement Predictive Maintenance models for long-term efficiency forecasting.

Integrate findings into a real-time dashboard (Streamlit or Power BI).
