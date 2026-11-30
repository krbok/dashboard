<div align="center">

# 📊 Profit Pulse — Price Prediction & Practice Zone

**The learning side of Profit Pulse: an LSTM stock price predictor, a paper-trading practice zone and a daily learning dashboard.**

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![TensorFlow](https://img.shields.io/badge/TensorFlow%20%2F%20Keras-FF6F00?style=flat-square&logo=tensorflow&logoColor=white)
![Streamlit](https://img.shields.io/badge/Streamlit-FF4B4B?style=flat-square&logo=streamlit&logoColor=white)
![Flask](https://img.shields.io/badge/Flask-000000?style=flat-square&logo=flask&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black)

</div>

Part of Profit Pulse, alongside [krbok/stock](https://github.com/krbok/stock) (accounts and market dashboard) and [krbok/community](https://github.com/krbok/community) (real-time chat).

## What's inside

### 🎯 Stock price predictor (Streamlit)
- Pick a ticker or type your own, and a date range; prices are pulled from Yahoo Finance
- Stock data overview and technical analysis with 100-day and 250-day moving averages
- Price predictions from a trained Keras LSTM model (`Latest_Stock_Price_Model.keras`)
- The training notebook is included: `Stock-Price-Prediction using LSTM.ipynb`

### 🕹️ Practice zone
- Search a stock, then buy and sell with virtual money
- Your portfolio and full transaction history

### 📚 Learning dashboard
- Tutorial carousel and recommended resources
- Daily investment tip, word of the day and fact of the day
- Question of the day with a points balance

### 📰 News service (Flask)
- A small API at `/api/news` that returns the latest market headlines for the dashboard

## Getting started

```bash
git clone https://github.com/krbok/dashboard.git
cd dashboard/finalllll
pip install streamlit pandas numpy tensorflow matplotlib yfinance scikit-learn flask flask-cors requests beautifulsoup4
```

```bash
# price predictor
streamlit run web_stock_price_predictor.py

# news API
python news.py
```

The dashboard and practice zone are static pages: open `index.html` and `practicee-zone.html` in a browser.

## Project structure

```
finalllll/web_stock_price_predictor.py   Streamlit predictor
finalllll/Latest_Stock_Price_Model.keras trained LSTM model
finalllll/Stock-Price-Prediction using LSTM.ipynb   training notebook
finalllll/news.py                        Flask news API
finalllll/index.html, dashboard.html     learning dashboard
finalllll/practicee-zone.html            paper trading
```

## Author

**Kritik** · [GitHub](https://github.com/krbok) · [Portfolio](https://krbok.github.io)
