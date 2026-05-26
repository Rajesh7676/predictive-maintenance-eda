# Predictive Maintenance — Industrial Equipment Failure Detection
Industrial equipment failure prediction using  sensor data EDA and anomaly detection Microsoft Azure Predictive Maintenance dataset

## Dataset
- Source: Microsoft Azure Predictive Maintenance — Kaggle
- 100 machines, 470,424 hourly sensor readings
- 5 files: telemetry, failures, errors, maintenance, machine info

## Key Findings
- All 4 sensors follow normal distribution under healthy conditions
- comp2 highest failures (259) at young age — suggests design defect
- comp4 failures age-related — deterioration after 15 years
- Critical failure spikes at age 10 and 14 years
- Voltage drop below 172V + rotation above 440 RPM = early warning signal
- 50% of failures occur within 98 days of first error

## Maintenance Window
- 41 days post-error — deterioration begins
- 41-98 days — optimal maintenance window
- 98+ days — critical, immediate action needed

## Anomaly Detection
- Isolation Forest — 4,625 anomalies flagged out of 470,424
- Machine 7 — highest anomalies (490) — 10 actual failures
- Anomaly count directly correlates with failure frequency

## Tools Used
Python, Pandas, Matplotlib, Seaborn, Scikit-learn, Google Colab

## Dataset
kaggle.com/datasets/arnabbiswas1/microsoft-azure-predictive-maintenance
