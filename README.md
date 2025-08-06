Drought Detection from Satellite Rainfall Time Series
Tools: Python, pandas, XGBoost, scikit-learn, matplotlib

This project focuses on detecting drought conditions in Sub-Saharan Africa using TAMSAT (Tropical Applications of Meteorology using SATellite data) daily rainfall estimates. The objective was to build a model that could flag the early onset of droughts based on historical rainfall patterns.

Key Components

Data Source: TAMSAT v3 rainfall time series — daily rainfall values aggregated to dekadal (10-day) and monthly levels for specified regions.

Preprocessing:

Aggregated rainfall data by month

Computed rolling averages, cumulative deficits, and z-score anomalies

Labeled drought conditions based on rainfall deviation thresholds or SPI proxies

Modeling Approaches:

Evaluated baseline statistical thresholds

Trained XGBoost classifier using engineered time-series features (e.g., lag values, cumulative rainfall)

Compared performance with Logistic Regression, Random Forest, and ARIMA-like methods

Results:

XGBoost outperformed baselines in detecting drought onset up to 1 month in advance

Achieved [insert accuracy/precision/recall if available] on validation data

Outcome:

Developed a Python-based workflow to visualize predictions and anomalies

Potential to support early warning systems and decision-making for agriculture and resource management

Example Outputs:

Drought alert flags visualized over time

Bar chart of rainfall vs threshold per month

Feature importance from XGBoost model

