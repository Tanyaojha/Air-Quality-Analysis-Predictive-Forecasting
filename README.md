# Air-Quality-Analysis-Predictive-Forecasting
This project provides an end-to-end data analysis and predictive modeling solution for urban air quality monitoring. By integrating multi-sensor chemical data with meteorological variables, it identifies pollution patterns and forecasts future air quality levels.


# AtmosphereInsight: Air Quality Analysis & Predictive Forecasting


## 📌 Project Overview
The **AtmosphereInsight** project is designed to monitor, analyze, and forecast air quality parameters. Using chemical sensor data collected from an Italian city, this project explores the relationship between various air pollutants and meteorological factors like temperature and humidity. 

The project aims to provide a clear visualization of pollution trends and utilize predictive modeling to estimate future air quality levels, assisting in environmental monitoring and public health awareness.

## 📊 Dataset Information
The dataset used in this project contains 9,357 instances of hourly averaged responses from an array of 5 metal oxide chemical sensors embedded in an Air Quality Chemical Multisensor Device.

**Key Features:**
- **Pollutants:** CO, Non-Metanic Hydrocarbons (NMHC), Benzene ($C_6H_6$), Total Nitrogen Oxides ($NO_x$), and Nitrogen Dioxide ($NO_2$).
- **Meteorological Data:** Temperature ($T$), Relative Humidity ($RH$), and Absolute Humidity ($AH$).
- **Temporal Data:** Hourly timestamps for time-series analysis.

## 📁 Project Structure
- `Air_Quality_Data.csv`: The processed dataset containing historical sensor readings and generated forecast values (`yhat`, `yhat_lower`, `yhat_upper`).
- `Air Quality Data Analysis & Prediction.pbix`: A Power BI file containing interactive dashboards, trend analysis, and predictive visualizations.

## 🚀 Key Features
- **Exploratory Data Analysis (EDA):** Insights into peak pollution hours and seasonal variations.
- **Pollutant Correlation:** Analysis of how temperature and humidity influence the concentration of different gases.
- **Time-Series Forecasting:** Predictive modeling (Prophet-based) to forecast future air quality metrics.
- **Interactive Dashboard:** A comprehensive Power BI report for user-friendly data exploration.

## 🛠️ Technologies Used
- **Power BI:** For data visualization and dashboard creation.
- **Python (Prophet/Pandas):** Used for data cleaning and generating time-series forecasts.
- **CSV:** Data storage format.

## 📈 Visualizations Included
1. **Pollutant Concentration Over Time:** Tracking how gases like CO and $NO_x$ fluctuate throughout the day.
2. **Humidity & Temperature Impact:** Heatmaps and scatter plots showing the correlation between weather and air quality.
3. **Forecast vs. Actual:** A comparison of predicted values against historical sensor data.

## 📖 How to Use
1. **Power BI:** Download the `.pbix` file and open it in Power BI Desktop to interact with the dashboard.
2. **Data Exploration:** The `Air_Quality_Data.csv` can be imported into any data analysis tool (Python, Excel, Tableau) for further custom analysis.

## 🤝 Contributing
Contributions, issues, and feature requests are welcome! Feel free to check the [issues page](link-to-your-issues).

## 📄 License
Distributed under the MIT License.
