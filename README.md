# Sales Forecasting System

Forecasting monthly retail sales using four years of historical data, with trend and seasonality analysis and a 6-month forecast.

## Objective
Analyse historical sales, understand monthly and yearly trends, and forecast the next six months to support stock and promotion planning.

## Dataset
- Source: https://www.kaggle.com/datasets/vivek468/superstore-dataset-final
- [rows] orders, 3 January 2014 to 30 December 2017 (48 months)
- Key columns: Order Date, Sales, Category, Region

## Workflow
1. Loaded and inspected the data
2. Cleaned it: converted dates (format detected automatically), removed duplicates and invalid rows
3. Aggregated daily orders into a monthly sales series
4. Analysed yearly trend, seasonality, category and region
5. Built a Linear Regression model using a time trend and month-of-year features
6. Tested it on the last 6 months and compared it with a trend-only model
7. Forecast the next 6 months and built charts and a dashboard

## Tools
Python, pandas, NumPy, scikit-learn, Matplotlib, Seaborn, Plotly, Google Colab

## Key results
- Yearly sales grew 51.4% from 2014 to 2017 (484,247 to 733,215)
- Strongest months: November, December, September. Weakest: February, January
- Model error (MAPE): 17.1% with seasonality vs 29.3% trend-only
- Forecast: about 311,995 over the next 6 months, 21.4% above the same months last year

## Recommendations
- Prepare stock and staffing ahead of the busiest months
- Run promotions in the slow months
- Focus on Technology and review Office Supplies using profit data
- Re-run the forecast monthly

## Limitations
- Uses past sales only (no promotions, prices or economic factors)
- 48 months of data, so the forecast is a rough guide
- A MAPE of about 17% means figures are indicative, not exact

## Repository structure
cognevance_SalesForecastingSystem/
├── README.md
├── data/
│   ├── [original CSV]
│   └── sales_clean.csv
├── notebooks/
│   └── sales_forecasting.ipynb
└── reports/
    ├── Sales_Forecasting_Report.pdf
    └── figures/

## Author
Rutuja Jadhav
