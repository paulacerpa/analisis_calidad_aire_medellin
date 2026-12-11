# Air Quality Analysis in Medellín, Colombia.

## 1. Project Overview

This project explores air quality in Medellín and the Aburrá Valley, Colombia, focusing on PM2.5 (fine particulate matter) concentrations recorded by air quality monitoring stations.

The analysis uses historical air quality data from July 2023 to July 2024 to identify pollution patterns, compare monitoring stations, evaluate temporal variations, and explore whether previous daily PM2.5 levels can help predict subsequent concentrations.

This project was developed as part of a Data Analytics Bootcamp.

## 2. Project Objectives

Analyze daily PM2.5 concentrations across monitoring stations.

Identify geographical differences in air pollution levels.

Examine monthly and weekly pollution patterns.

Identify days when PM2.5 concentrations exceeded the 37 µg/m³ reference threshold used in the dataset.

Explore the relationship between consecutive daily PM2.5 measurements.

Develop and evaluate a simple linear regression model to estimate daily PM2.5 concentrations.

## 3. Tools & Technologies

Python: Main programming language.

Pandas: Data manipulation, cleaning and exploratory analysis.

NumPy: Numerical computations and linear regression calculations.

Matplotlib: Data visualization and graphical analysis.

Google Colab: Cloud-based development environment.

## 4. Methodology

The project followed these analytical stages:

1. Data Loading and Exploration

Imported historical air quality data.

Examined dataset dimensions, variables and missing values.

Analyzed 5,832 observations across 17 monitoring stations.

2. Exploratory Data Analysis (EDA)

Compared average PM2.5 concentrations by monitoring station.

Examined monthly variations in pollution levels.

Compared weekday and weekend concentrations.

Identified observations exceeding the 37 µg/m³ reference threshold.

3. Predictive Analysis

Created consecutive-day observations for each monitoring station.

Explored the relationship between previous-day and current-day PM2.5 concentrations.

Applied a simple linear regression model.

Evaluated prediction errors using Mean Absolute Error (MAE).

Compared model performance against alternative prediction rules.

## 5. Key Findings

The analysis identified 180 station-day observations above the 37 µg/m³ reference threshold.

Estación Tráfico Centro recorded the highest average PM2.5 concentration among the monitoring stations (27.1 µg/m³).

March 2024 presented the highest monthly average PM2.5 concentration (30.8 µg/m³).

Weekday concentrations averaged 18.9 µg/m³, compared with 17.7 µg/m³ on weekends.

The linear regression model achieved an R² of 0.691, indicating a positive relationship between consecutive daily PM2.5 measurements.

Model Evaluation

Prediction approach

MAE

Linear regression

3.22

Previous day = current day

3.39

Overall average

5.81

The regression model achieved the lowest MAE among the three approaches evaluated.

For threshold alerts, the model detected 63 of 178 observations above the reference threshold (35% detection rate), with 18 false alarms. This highlights the difference between estimating pollution concentrations and reliably detecting high-pollution events.

## 6. Conclusion

The analysis reveals temporal and geographical variations in PM2.5 concentrations across the Medellín metropolitan area.

The results demonstrate how Python-based exploratory data analysis, statistical techniques and basic predictive modeling can help identify air pollution patterns and investigate relationships in environmental datasets.

The project also highlights the importance of evaluating predictive models beyond overall error, particularly when identifying potentially critical pollution events.

## 7. Project Files

Analisis_de_datos_proyecto_Aire.ipynb: Jupyter Notebook containing the complete analysis, calculations, visualizations and predictive modeling.

## 8. Author

María Paula Cerpa Velásquez
Finance and International Business Professional | Data Analytics

Developed as part of a Data Analytics Bootcamp.

Note: The original dataset is not included in this repository. The notebook requires the original ZIP file containing aire/aire_pm25_diario.csv to reproduce the analysis.

## 9. Dataset & Data Source

The dataset was provided as part of the Data Analytics Bootcamp and contains historical PM2.5 air quality measurements from monitoring stations in Medellín and the Aburrá Valley, Colombia.

The project uses this dataset to explore environmental data, identify pollution patterns, and develop predictive models.

Data period: July 2023 – July 2024
Observations: 5,832
Monitoring stations: 17

## 7. Project Visualizations

### PM2.5 Average by Monitoring Station
![PM2.5 by Station](images/pm25_by_station.png)

### Monthly PM2.5 Trend
![Monthly PM2.5 Trend](images/monthly_pm25_trend.png)

### PM2.5 by Day of the Week
![PM2.5 by Weekday](images/pm25_by_weekday.png)

### PM2.5 Prediction Model
![PM2.5 Prediction Model](images/pm25_prediction_model.png)
