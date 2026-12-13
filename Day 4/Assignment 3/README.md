# Day 4 — Assignment 3: IoT Sensor Data Analysis

## Objectives
Clean raw IoT telemetry, detect machine health risks, analyze hourly temperature and vibration patterns, and export cleaned data and charts.

## Concepts Covered
- Sensor data cleaning & outlier handling
- Time-series aggregation
- Factory & device health visualization

## Files Included
- `code/Assignment_3_IoT_Sensor_Data_Analysis.ipynb`
- `data/iot_sensor_data_raw.csv`
- `data/iot_sensor_data_raw.xlsx`
- `output/`

## Dataset Information
`data/iot_sensor_data_raw.csv` and `.xlsx` containing device telemetry readings.

## How to Execute
Execute `code/Assignment_3_IoT_Sensor_Data_Analysis.ipynb` from `code/`.

## Dependencies
- `pandas`
- `numpy`
- `matplotlib`
- `seaborn`
- `openpyxl`

## Expected Outputs
- `output/iot_sensor_data_cleaned.csv`
- Hourly temperature, vibration, machine health, and maintenance priority PNG charts in `output/`.
