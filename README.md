# Stock Market Prediction System

A Django web app that visualizes live market activity and generates short-horizon stock predictions. The UI has been fully refreshed while keeping the core forecasting workflow intact.

## Highlights
- Live overview chart for top 15 large-cap tickers
- Recent snapshot table with dynamic OHLC + volume
- Prediction page with historical price chart + forecast chart
- Ticker directory for quick symbol lookup

## Tech Stack
- Backend: Django
- Data: yfinance (primary), Alpha Vantage (fallback)
- ML: scikit-learn (Linear Regression)
- Visualization: Plotly
- Database: SQLite

## Setup

### 1) Clone
```bash
git clone https://github.com/Gayathri8282/Stock-Market-Prediction-Gaya.git
cd Stock-Market-Prediction-Gaya
```

### 2) Create and activate a virtual environment
Windows:
```bash
python -m venv venv
venv\Scripts\activate
```
macOS/Linux:
```bash
python3 -m venv venv
source venv/bin/activate
```

### 3) Install dependencies
```bash
pip install -r requirements.txt
```

### 4) Configure environment variables
Create a `.env` file in the project root:
```env
ALPHAVANTAGE_API_KEY=your_key_here
```
Use `.env.example` as a template.

### 5) Run migrations
```bash
python manage.py migrate
```

### 6) Start the server
```bash
python manage.py runserver
```

Open: http://127.0.0.1:8000/

## Notes
- Alpha Vantage free tier is rate-limited. The app automatically falls back to yfinance when limits are hit.
- Predictions are based on historical daily prices and are for educational use only.

## Disclaimer
This software is for educational purposes only. Use at your own risk. The authors assume no responsibility for trading outcomes.
