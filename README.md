# Netflix Stock Price Forecasting

Time Series Forecasting project using ARIMA, Auto ARIMA, and RNN models to predict Netflix stock prices.

---

## Project Overview

This project focuses on forecasting Netflix stock prices using different time series and deep learning techniques.

The project includes:

- Time series visualization
- Stationarity checking
- Differencing
- ACF and PACF analysis
- ARIMA forecasting
- Auto ARIMA forecasting
- RNN forecasting
- Forecast evaluation using MAE and MSE

---

## Dataset

The dataset contains historical Netflix stock prices, including:

- Date
- Open price
- High price
- Low price
- Close price
- Volume

---

## Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Statsmodels
- Scikit-learn
- PyTorch
- pmdarima

---

## Project Structure

```bash
netflix-stock-price-forecasting/
│
├── data/
│   └── netflix_stock.csv
│
├── images/
│   ├── original_time_series.png
│   ├── acf_pacf_plot.png
│   ├── seasonal_decomposition.png
│   ├── arima_forecast.png
│   ├── auto_arima_forecast.png
│   └── rnn_forecast.png
│
├── notebook/
│   └── netflix_stock_forecasting.ipynb
│
├── README.md
├── requirements.txt
└── .gitignore
```

---

## Forecasting Models

### ARIMA
Traditional statistical forecasting model for time series prediction.

### Auto ARIMA
Automatically selects the best ARIMA parameters.

### RNN
Deep learning recurrent neural network model for sequential forecasting.

---

## Results

The project compares forecasting performance using:

- MAE (Mean Absolute Error)
- MSE (Mean Squared Error)

Different models are evaluated to determine the most suitable forecasting approach.

---

## How to Run

Install required libraries:

```bash
pip install -r requirements.txt
```

Run the notebook:

```bash
jupyter notebook
```

---

## Author

Vũ Thảo Vi