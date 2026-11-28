# SWYNEX-Exploratory-Data-Analysis

Exploratory Data Analysis (EDA) of the cleaned Titanic dataset from Task 1, done with Python (pandas, matplotlib).

## Files
- `eda_analysis.py` - analysis code
- `summary_statistics.csv` - mean, median, min, max etc.
- `chart1` to `chart6` PNG files - charts

## Dataset
890 passengers, 12 columns (cleaned in Task 1).

## Key statistics
- Overall survival rate: 38.3%
- Average age: 29.4 years; median fare: 14.45
- Fare outliers: 116 passengers paid unusually high fares (max 512.33)
- Passengers with zero fare: 15

## 6 Insights
1. **Women survived far more than men.** Female survival was 74.2% versus 18.8% for males.
2. **Class mattered.** 1st class survival was 63.0%, 2nd class 47.3% and 3rd class 24.1%.
3. **Children had a better chance.** Children (0-12) survived at 57.4% compared with 40.0% for adults (36-60).
4. **Richer passengers paid much more.** Median fare was 60.29 in 1st class versus 8.05 in 3rd class.
5. **Port of boarding shows a pattern.** Survival by port: Cherbourg (C) 55.1%, Queenstown (Q) 39.0%, Southampton (S) 33.9%.
6. **Anomalies exist in fares.** 116 outlier fares and 15 zero-fare tickets were found; the correlation chart shows Pclass and Fare are strongly linked (negative correlation of -0.55).

## How to run
```
pip install pandas matplotlib
python eda_analysis.py
```
