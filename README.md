# OPERA-Data-Scripts

## opera_primaryraw_to_pulses.py
Extracts pulse info from OPERA 'PrimaryRaw' `.raw` files.

Example useage:

```python3
python opera_primaryraw_to_pulses.py .\OPERA_PrimaryRaw_12345678.raw
```

## opera_raw_csv_to_pulses.py
Extracts pulse info from OPERA 'Raw' `.csv` files (from older datasets whose 'pulses' column follow the `(xx.x,yy.y,[i0,i1,...,i9])` format).

Example useage:

```python3
python opera_raw_csv_to_pulses.py .\OPERA_0d12c209dab6fad9_Raw_20241220.csv
```