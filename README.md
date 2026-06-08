# Bitcoin Sentiment Analysis

A data analysis project exploring the relationship between Bitcoin price movements and market sentiment indicators.

## Project Structure

```
bitcoin-sentiment-analysis/
│
├── data/
│   ├── historical_data.csv     # Bitcoin OHLCV historical price data
│   └── fear_greed.csv          # Crypto Fear & Greed Index data
│
├── notebook/
│   └── analysis.ipynb          # Exploratory data analysis & modeling
│
├── report/
│   └── report.pdf              # Final analysis report
│
└── README.md
```

## Setup

```bash
pip install pandas numpy matplotlib seaborn plotly streamlit
```

## Usage

Run the dashboard:
```bash
cd dashboard
streamlit run app.py
```
