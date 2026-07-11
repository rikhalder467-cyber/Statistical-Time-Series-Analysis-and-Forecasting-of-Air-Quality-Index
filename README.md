# Air Quality Index Forecasting Using Statistical Time Series Models

## Overview

This project focuses on forecasting the **Air Quality Index (AQI)** using classical statistical time series forecasting techniques. The objective is to analyze historical air quality data, identify temporal patterns, and develop reliable forecasting models for predicting future AQI values.

The project includes comprehensive data preprocessing, exploratory data analysis, statistical hypothesis testing, and both univariate and multivariate time series forecasting models.

---

## Project Objectives

- Analyze historical air quality data.
- Perform extensive Exploratory Data Analysis (EDA).
- Handle missing values and prepare the dataset for modeling.
- Identify significant variables using statistical tests.
- Forecast future AQI using classical time series models.
- Compare the performance of different forecasting techniques.

---

## Dataset

**Dataset:** India Air Quality Dataset (City-wise Hourly AQI)

The dataset contains:

- Air Quality Index (AQI)
- PM2.5
- PM10
- NO
- NO₂
- NOx
- NH₃
- CO
- SO₂
- O₃
- Benzene
- Toluene
- Xylene
- Date & Time
- City Information

---

## Project Workflow

### 1. Data Collection

- Load and inspect the dataset
- Understand feature types
- Check data dimensions

---

### 2. Data Preprocessing

- Missing value treatment
- Datetime conversion
- Sorting observations chronologically
- Feature selection
- Data cleaning

---

### 3. Exploratory Data Analysis

- Distribution analysis
- Trend visualization
- Correlation analysis
- Seasonal patterns
- Time series visualization

---

### 4. Statistical Analysis

ANOVA (Analysis of Variance) was performed to identify variables that significantly influence the Air Quality Index.

---

### 5. Time Series Forecasting Models

#### ARIMA

- Univariate forecasting
- Stationarity analysis
- Parameter estimation
- Future AQI prediction

#### SARIMAX

- Seasonal time series forecasting
- Incorporates seasonal effects
- Improved forecasting performance

#### VAR (Vector Autoregression)

- Multivariate forecasting
- Captures relationships among multiple pollutants
- Predicts AQI using correlated environmental variables

---

## Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Statsmodels
- Scikit-learn
- SciPy

---

## Project Structure

```
Air-Quality-Forecasting/
│
├── data/
│   └── city_hour.csv
│
├── notebooks/
│   └── Air_Quality_Forecasting.ipynb
│
├── images/
│
├── README.md
│
├── requirements.txt
│
└── LICENSE
```

---

## Results

The project demonstrates the effectiveness of classical statistical forecasting models for Air Quality Index prediction.

Model comparison includes:

- ARIMA
- SARIMAX
- VAR

The forecasting results provide valuable insights into future air quality trends and can support environmental monitoring and policy planning.

---

## Applications

- Environmental Monitoring
- Smart Cities
- Public Health
- Pollution Control
- Government Decision Support
- Climate Analytics

---

## Future Improvements

- Incorporate weather variables
- Add Prophet model
- Hyperparameter optimization
- Interactive dashboard
- Real-time AQI prediction
- Model deployment using Flask or Streamlit

---

## Installation

Clone the repository

```bash
git clone https://github.com/yourusername/Air-Quality-Forecasting.git
```

Navigate to the project directory

```bash
cd Air-Quality-Forecasting
```

Install dependencies

```bash
pip install -r requirements.txt
```

Run the Jupyter Notebook

```bash
jupyter notebook
```

---

## Author

**Your Name**

Machine Learning | Data Science | Time Series Forecasting

---

## License

This project is licensed under the MIT License.
