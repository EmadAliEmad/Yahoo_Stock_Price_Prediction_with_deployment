# 📈 Yahoo Stock Price Forecasting (SARIMAX + Streamlit)

An interactive Streamlit app that forecasts Yahoo's closing stock price with a SARIMAX time-series model. Pick a date, and the app trains on the history before it, forecasts the next days with walk-forward validation, plots the result and reports the RMSE.

## ✨ What it does

- **Pick any date** in the dataset as the split point between history and future.
- **Walk-forward forecasting:** a SARIMAX(1,1,1)(1,1,1,12) model is refit on a rolling 120-day window and predicts one step at a time over a 5-day horizon.
- **Evaluation:** RMSE between the forecast and the real closing prices.
- **Plot:** train, test and predicted prices on one chart.

## 🛠️ Tech stack

Python · pandas · NumPy · statsmodels (SARIMAX) · scikit-learn · Matplotlib · Streamlit

## 📁 Project structure

```
├── app.py                 # Streamlit app: data loading, walk-forward SARIMAX, plot, RMSE
├── yahoo_stock.csv        # Daily Yahoo stock prices (Date, Close, ...)
├── sarimax_model.pkl      # A trained SARIMAX model
├── requirements.txt       # Python dependencies
└── Time Series Forecasting with Yahoo Stock Price.pptx   # Project presentation
```

## 🚀 Run it locally

```bash
git clone https://github.com/EmadAliEmad/Yahoo_Stock_Price_Prediction_with_deployment.git
cd Yahoo_Stock_Price_Prediction_with_deployment

python -m venv env
# Windows: .\env\Scripts\activate
# Linux/macOS: source env/bin/activate

pip install -r requirements.txt
streamlit run app.py
```

Then open the local URL Streamlit prints, choose a date and read the forecast.

## 🔧 Tuning

- `order` and `seasonal_order` in `app.py` set the SARIMAX parameters.
- `training_window` (120) sets how many past days each refit sees.
- `HORIZON` (5) sets how many days ahead to forecast.

## 👤 Author

**Emad Ali Emad**, AI & data engineer · [Portfolio](https://emadaliemad.github.io/EmadAliEmad/) · [LinkedIn](https://www.linkedin.com/in/emad-ali-emad-886647199/) · [GitHub](https://github.com/EmadAliEmad)
