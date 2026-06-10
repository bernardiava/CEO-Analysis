# CEO Stock Analysis

This repository contains stock price data and analysis for various companies, focusing on CEO-related financial metrics and stock performance.

## Overview

This project analyzes historical stock data for multiple tickers including:
- **ACN** - Accenture
- **ASGN** - ASGN Incorporated
- **ATI** - ATI Inc.
- **BK** - Bank of New York Mellon
- **CCRN** - Cross Country Healthcare
- **HAIN** - Hain Celestial Group
- **KELYA** - Kelly Services
- **MCD** - McDonald's Corporation
- **WFC** - Wells Fargo & Company

## Data Files

### Individual Stock Data
- `CEO ACN.csv` - Accenture stock data (~252 trading days)
- `CEO ASGN.csv` - ASGN Incorporated stock data (~252 trading days)
- `CEO ATI.csv` - ATI Inc. stock data (~252 trading days)
- `CEO BK.csv` - Bank of New York Mellon stock data (~252 trading days)
- `CEO CCRN.csv` - Cross Country Healthcare stock data (~252 trading days)
- `CEO HAIN.csv` - Hain Celestial Group stock data (~503 trading days)
- `CEO KELYA.csv` - Kelly Services stock data (~252 trading days)
- `CEO MCD.csv` - McDonald's stock data (~252 trading days)
- `CEO WFC.csv` - Wells Fargo stock data (~252 trading days)

### Combined Data
- `CEO.csv` - Combined dataset with all tickers (505 rows)

Each CSV file contains the following columns:
- **Date** - Trading date
- **Open** - Opening price
- **High** - Highest price during the trading day
- **Low** - Lowest price during the trading day
- **Close** - Closing price
- **Adj Close** - Adjusted closing price (accounts for dividends and splits)
- **Volume** - Trading volume

## Analysis Notebook

- `CEO analysis.ipynb` - Jupyter notebook containing stock analysis code using:
  - pandas - Data manipulation and analysis
  - yfinance - Yahoo Finance API for downloading stock data
  - matplotlib - Data visualization
  - numpy - Numerical computations
  - statsmodels - Statistical modeling
  - pandas_datareader - Financial data access

## Requirements

To run the analysis notebook, you'll need:

```bash
pip install pandas yfinance matplotlib numpy statsmodels pandas_datareader jupyter
```

## Usage

1. Clone this repository
2. Install the required dependencies
3. Open `CEO analysis.ipynb` in Jupyter Notebook or JupyterLab
4. Run the cells to perform stock analysis

## License

This project is licensed under the terms specified in the [LICENSE](LICENSE) file.

## Data Source

Stock data was retrieved from Yahoo Finance using the yfinance library.
