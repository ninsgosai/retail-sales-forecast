# Retail Sales Forecast

A linear forecast of monthly U.S. retail sales from January 1992 through May 2016. The series is `retail_sales.csv`, 293 months with no gaps and no missing values. The notebook `retail_sales_forecast.ipynb` was executed with the last 12 months held out in calendar order. A view link is in `COLAB_LINK.txt`.

## Model

The features are a month index and month indicators. Both are known before the month arrives, so the forecast does not use later sales. January is the reference month. The fitted trend is about 967 sales units per month, and December sits about 78,376 above January.

## Holdout result

June 2015 through May 2016:

- Linear regression: RMSE 10,286.8, MAE 7,673.7, R² 0.8660.
- Same month last year: RMSE 13,468.0, MAE 11,994.3, R² 0.7704.

The largest miss is December 2015: actual sales 518,253, forecast 493,159.

## Technology stack

- Python 3
- Pandas
- scikit-learn
- Matplotlib

## Run

```bash
pip install pandas scikit-learn matplotlib
```

Open `retail_sales_forecast.ipynb` from this folder.
