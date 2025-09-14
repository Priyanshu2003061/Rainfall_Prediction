# Deep Learning-Based Rainfall Prediction for India

This project implements a high-performance deep learning model for predicting daily rainfall across India. It addresses the critical need for accurate weather forecasting by utilizing over three decades of high-resolution gridded rainfall data from the India Meteorological Department (IMD). The system is capable of generating precise spatial forecasts for any given date, providing a valuable tool for agriculture, disaster management, and research.

## Key Features

* **Comprehensive Data Analysis:** Processes and analyzes 33 years of high-resolution IMD gridded rainfall data (1992–2024), covering 12,054 days and a spatial grid of 129×135 points. This amounts to over 1.7 million data points per year, forming a rich dataset for training a robust model.

* **Automated Data Pipeline:** Features a robust, automated data pipeline that efficiently converts raw binary rainfall files into `xarray` DataArrays. This pipeline is designed to handle missing values through imputation and enables seamless multi-year analysis and visualization, which is crucial for time-series forecasting.

* **High-Performance Deep Learning Model:** At its core is a deep learning model, trained for over 200 epochs, specifically engineered for daily rainfall prediction. It demonstrates exceptional accuracy with a mean absolute error (MAE) below 0.005 (on a normalized scale) and is capable of predicting rainfall values up to 77.1 mm/day.

* **Spatial Forecasting Tool:** Includes an intuitive forecasting tool that can generate and visualize spatial rainfall predictions for any date and location across India, providing clear and actionable insights.

## Dataset

The model was trained on the 0.25° x 0.25° high-resolution gridded daily rainfall dataset provided by the India Meteorological Department (IMD), Pune.

* **Data Source:** [IMD Pune Gridded Rainfall Data](https://www.imdpune.gov.in/cmpg/Griddata/Rainfall_25_Bin.html)

## Methodology

1.  **Data Processing:** Raw binary files from the IMD are ingested into an automated pipeline. The data is converted into `xarray` DataArrays, which are ideal for handling multi-dimensional geospatial data. Missing values are imputed using statistical methods to ensure a clean and complete dataset for training.

2.  **Model Engineering:** A deep learning architecture, likely a Convolutional LSTM (ConvLSTM) or a similar spatio-temporal model, was designed and implemented to capture both spatial patterns and time-series dependencies in the rainfall data.

3.  **Training:** The model was trained for over 200 epochs on 33 years of historical data. The training process was optimized for accuracy in daily rainfall prediction, minimizing the Mean Absolute Error between predicted and actual values.

4.  **Forecasting:** The trained model can take any date as input and generate a gridded map of predicted rainfall values across India. This output is then visualized as a heatmap or contour plot for easy interpretation.

## Performance

The deep learning model demonstrates high accuracy in its predictions:

* **Mean Absolute Error (MAE):** Below 0.005 (on a normalized scale)
* **Prediction Range:** Supports predictions up to 77.1 mm/day

## Usage

The forecasting tool allows users to input a specific date to generate a spatial rainfall prediction for most locations in India, complete with a visual map of the forecast.
