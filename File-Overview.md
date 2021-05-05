# File Overview

This page provides on overview over the files located on the shared drive.

## Data sets

**Most data files are preprocessed and stored in Parquet format.** The Parquet format offers compressed, efficient columnar data representation (learn more about [Parquet](https://parquet.apache.org/documentation/latest/)).

To use them, simply read them in as Pandas DataFrame. For large data sets, it is recommended to read them in as Dask DataFrame, as this allows parallel computation. A Dask DataFrame is a large parallel DataFrame composed of many smaller Pandas DataFrames, split along the index (learn more about [Dask](https://docs.dask.org/en/latest/dataframe.html)).

Note: A peculiarity of saving Pandas dataframes as Parquet is that "**parquet must have string column names**". If dataframes have e.g. integer column names, these must be converted to strings before saving. So don't be surprised if you find string column names in the data frames read from Parquet (it's probably rather rare to have non-string column names anyway).

You can read in Parquet files as Pandas or Dask DataFrame as follows:

```python
import pandas as pd
import dask.dataframe as dd
import pyarrow as pa

# Specify the file path valid for your machine including the file name, e.g. './data/chartevents_subset.parquet'
filepath = './insert/your/path/filename.parquet'

# To read Parquet file as Dask DataFrame
ddf = dd.read_parquet(filepath, engine='pyarrow')

# To read Parquet file as Pandas DataFrame
pdf = pd.read_parquet(filepath, engine='pyarrow')
```

The following data sets are available:
* **`chartevents_subset.parquet`** (9175037 rows × 15 columns, 109 MB)
  * Subset of the MIMIC-III data set called `CHARTEVENTS.csv` (see also respective [MIMIC schema website](https://mit-lcp.github.io/mimic-schema-spy/tables/chartevents.html))
  * No change in columns, all have been kept.
  * The number of rows has been significantly reduced by filtering for specific ITEMIDs and removing rows without ICUSTAY_ID:
    * ```python
      import pandas as pd
      import dask.dataframe as dd
      import pyarrow as pa
      from dask.diagnostics import ProgressBar
      
      # Read CHARTEVENTS.csv as Dask DataFrame
      # Data types based on MIMIC schema specification https://mit-lcp.github.io/mimic-schema-spy/tables/chartevents.html
      # Problem: Complicated use of intger data types with NaNs in Pandas, see https://pandas.pydata.org/pandas-docs/stable/user_guide/gotchas.html#nan-integer-na-values-and-na-type-promotions
      # Decision: Floats and integers are read in as 'float64', strings as 'object', and timestamps via Dask's parse_dates provided for this purpose.
      chartevents = dd.read_csv('../mimic/CHARTEVENTS.csv', parse_dates=['CHARTTIME','STORETIME'], dtype={
          'ROW_ID': 'float64', # int4 according to specification
          'SUBJECT_ID': 'float64', # int4 according to specification
          'HADM_ID': 'float64', # int4 according to specification
          'ICUSTAY_ID': 'float64', # int4 according to specification
          'ITEMID': 'float64', # int4 according to specification
          'CGID': 'float64', # int4 according to specification
          'VALUE': 'object',
          'VALUENUM': 'float64', # float8 according to specification
          'VALUEUOM': 'object',
          'WARNING': 'float64', # int4 according to specification
          'ERROR': 'float64', # int4 according to specification
          'RESULTSTATUS': 'object',
          'STOPPED': 'object'})
      
      # Create set of relevant ITEMIDs to filter by
      itemid_filter = [220045, 220046, 220047, 220179, 223751, 223752, 220180, 220277, 223769, 223770]
      # 220045 Heart Rate
      # 220046 Heart rate Alarm - High
      # 220047 Heart Rate Alarm - Low
      # 220179 Non Invasive Blood Pressure systolic
      # 223751 Non-Invasive Blood Pressure Alarm - High
      # 223752 Non-Invasive Blood Pressure Alarm - Low
      # 220180 Non Invasive Blood Pressure diastolic
      # 220277 O2 saturation pulseoxymetry
      # 223769 O2 Saturation Pulseoxymetry Alarm - High
      # 223770 O2 Saturation Pulseoxymetry Alarm - Low
      
      with ProgressBar():
          # Filter by ITEMIDs
          chartevents_subset = chartevents[chartevents.ITEMID.isin(itemid_filter)]
          # Drop rows without ICUSTAY_ID (The ICUSTAY_ID is missing in 1811 rows, so these are removed.)
          chartevents_subset = chartevents_subset.dropna(how='any', subset=['ICUSTAY_ID'])
          # Keep only the rows for which no error occurred, which is coded by a 0. (5584 rows are dropped because the boolean ERROR column equals 1, indicating an error.)
          chartevents_subset = chartevents_subset[chartevents_subset.ERROR.isin([0])]
          # Apply the previously defined commands to the Dask DataFrame, resulting in the desired Pandas DataFrame.
          chartevents_subset = chartevents_subset.compute()
          # Computing duration on Marius' laptop (Intel i5-5200U CPU @ 2.20GHz): 21min
      
      # Sort the rows (not essential, but gives a better overview)
      chartevents_subset = chartevents_subset.sort_values(by=['ICUSTAY_ID', 'CHARTTIME','ITEMID'])
      
      # Rest index
      chartevents_subset = chartevents_subset.reset_index(drop=True)
      
      # Save as parquet file
      pd.DataFrame(chartevents_subset).to_parquet('../data/chartevents_subset.parquet', engine='pyarrow')
      ```
* **`unique_icustays_in_chartevents_subset.parquet`** (23446 rows × 1 columns, 138 KB)
  * This DataFrame contains only the ICUSTAY_ID column, which contains all unique ICUSTAY_IDs contained in `chartevents_subset.parquet`.
    * ```python
      import pandas as pd
      import pyarrow as pa
      
      # Read chartevents_subset from parquet file to pandas data frame
      chartevents_subset = pd.read_parquet('../data/chartevents_subset.parquet', engine='pyarrow')
      
      # Compute unqiue ICU stays in chartevents_subset 
      unique_icustays_in_chartevents_subset = pd.Series(chartevents_subset.ICUSTAY_ID.unique()).rename('ICUSTAY_ID')
      
      # Save as parquet file (To do this, the Pandas Series must be converted to a Pandas DataFrame.)
      pd.DataFrame(unique_icustays_in_chartevents_subset).to_parquet('../data/unique_icustays_in_chartevents_subset.parquet', engine='pyarrow')
      ```
* **`unique_icustays_in_chartevents.parquet`** (60841 rows × 1 columns, 410 KB)
  * Unique ICU stays in MIMIC-III data set called `CHARTEVENTS.csv` (see also respective [MIMIC schema website](https://mit-lcp.github.io/mimic-schema-spy/tables/chartevents.html))
  * Not available on server yet
  * Only column 'ICUSTAY_ID' has been kept, on which uniqueness has been applied.
