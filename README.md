# Week 3: Data Cleaning with Pandas

Cleaned a messy workout dataset (32 rows) using Pandas.

## Files
- week3_data_cleaning.ipynb: full cleaning code with outputs
- data.csv: original messy data
- cleaned_data.csv: cleaned data (28 rows)
- chart.png: visualisation

## Cleaning steps
- Removed 1 duplicate row
- Fixed Date column (removed quote characters, unified formats)
- Missing values: dropped 1 row with no Date, filled 2 missing Calories with the median
- Filtered rows: removed the 450-minute Duration outlier and 1 row where Pulse > Maxpulse
- New columns: Calories_per_min, Pulse_Increase, Weekday, Intensity

## Result
32 rows cleaned to 28 rows, with no missing values and no duplicates.
Sessions: 10 High, 10 Medium and 8 Low intensity.
