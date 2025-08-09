# wec_python

A small Python utility library for quick exploratory data analysis, feature wrangling, plotting, missing value imputation, and simple regression metrics.

- **Modules**: `summarystats`, `wrangle`, `plots`, `missingvalues`, `regressionMetrics`, `modelmetrics`
- **Dependencies**: pandas, numpy, scipy, scikit-learn, seaborn, matplotlib

## Installation

This repository is not published to PyPI. Use locally:

```bash
# from repository root
python -m venv .venv && source .venv/bin/activate
pip install --upgrade pip
pip install pandas numpy scipy scikit-learn seaborn matplotlib
```

## Quickstart

```python
import pandas as pd
from wec_python import summarystats, wrangle, plots, missingvalues, regressionMetrics

# Example data
df = pd.read_csv('mtcars1.csv')

# Summary statistics
stats_df = summarystats.summarystats.dataframestats(df)
print(stats_df.head())

# One-hot encode a categorical column
encoded = wrangle.wrangle.dummycode(df, 'cyl')

# Plot examples (will render with matplotlib backend)
plots.plots.hist(df, 'mpg')
plots.plots.scatterplot(df, 'mpg', 'hp')

# Simple imputation by median on a numeric column
imputed = missingvalues.missingvalues.ValueImputationMedian(df, 'hp', IndicatorCol=True)

# Regression metrics (predictions vs actual)
import numpy as np
actual = df['mpg']
preds = actual + np.random.normal(0, 1, size=len(actual))
metrics_df = regressionMetrics.performancemetrics.regression_metrics(preds, actual)
print(metrics_df)
```

Note: In this codebase, several functions are defined inside classes but intentionally used as class-level utilities (called via the class, not an instance). See API notes below.

## API Reference

### summarystats

- **Class**: `summarystats.summarystats`
  - `dataframestats(df: pandas.DataFrame) -> pandas.DataFrame`
    - **Description**: Computes per-column summary information for `df`, including types, counts of complete/missing records, numeric moments (mean, median, std, min, max, skewness), and an approximate flag for low-cardinality nominal variables (<= 31 unique values).
    - **Parameters**:
      - `df`: Input DataFrame
    - **Returns**: DataFrame with columns `VarName, VarType, CompleteRecords, MissingRecords, Average, Median, StandardDeviation, Min, Max, Possible_Nominal_UniqueRecords, Skewness`.
    - **Example**:
      ```python
      from wec_python import summarystats
      summary = summarystats.summarystats.dataframestats(df)
      ```

### wrangle

- **Class**: `wrangle.wrangle`
  - `dummycode(df: pandas.DataFrame, dummycode: str) -> pandas.DataFrame`
    - **Description**: One-hot encodes a categorical column `dummycode` and drops the original column.
    - **Example**:
      ```python
      from wec_python import wrangle
      encoded = wrangle.wrangle.dummycode(df, 'species')
      ```
  - `loopFolder(FilePath: str) -> pandas.DataFrame`
    - **Description**: Reads all `.csv` files in `FilePath`, concatenates them row-wise, resets the index, and drops the old `index` column.
    - **Example**:
      ```python
      combined = wrangle.wrangle.loopFolder('/path/to/csv/folder')
      ```

### plots

- **Class**: `plots.plots`
  - `boxplot(df: pandas.DataFrame, numericvar: str, nominalvar: str) -> None`
    - Uses seaborn to draw a boxplot with `x=numericvar`, `y=nominalvar`.
  - `hist(df: pandas.DataFrame, numericvar: str) -> None`
    - Univariate histogram (seaborn distplot) for the numeric column.
  - `barchart(df: pandas.DataFrame, nominalvar: str) -> None`
    - Bar chart of counts by `nominalvar` (descending).
  - `scatterplot(df: pandas.DataFrame, numericvar: str, numericvar_two: str) -> None`
    - Scatter/regression plot between two numeric variables.
  - `draw_histograms(df: pandas.DataFrame) -> None`
    - Draws a grid of histograms for all numeric columns. Grid size is decided by the count of numeric columns.

Examples:
```python
from wec_python import plots
plots.plots.hist(df, 'mpg')
plots.plots.scatterplot(df, 'mpg', 'hp')
```

### missingvalues

- **Class**: `missingvalues.missingvalues`
  - `ValueImputationMedian(df: pandas.DataFrame, Target: str, IndicatorCol: bool = False) -> pandas.DataFrame`
    - Fills missing values in `Target` with the median computed from complete cases. If `IndicatorCol=True`, adds a boolean indicator column named `f"{Target}_Missing"` before imputation.
  - `ValueImputationAverage(df: pandas.DataFrame, Target: str, IndicatorCol: bool = False) -> pandas.DataFrame`
    - As above, but uses the mean of complete cases.
  - `ValueImputationRegression(df: pandas.DataFrame, target: str) -> pandas.DataFrame`
    - Trains a linear regression on complete cases to predict `target` using the other columns as features, then imputes missing `target` values with the model predictions.
  - `ValueImputationKNN(df: pandas.DataFrame, target: str, k: int) -> pandas.DataFrame`
    - Uses a KNN classifier on scaled features to impute missing `target` values.
  - `Selectbest(df: pandas.DataFrame, target: str, k: int) -> None`
    - Performs a simple hold-out evaluation by hiding 10% of observed `target` values and printing MSE for the four imputation strategies above.

Usage notes:
- These are defined as class methods without `self`, so call them on the class: `missingvalues.missingvalues.ValueImputationMedian(...)`.
- All imputation methods temporarily drop rows with any NA to compute statistics/models, then re-append imputed rows. The returned DataFrame is a new object.

Examples:
```python
from wec_python import missingvalues
imputed_df = missingvalues.missingvalues.ValueImputationMedian(df, 'hp', IndicatorCol=True)
imputed_df = missingvalues.missingvalues.ValueImputationRegression(df, 'hp')
```

### regressionMetrics

- **Class**: `regressionMetrics.performancemetrics`
  - `regression_metrics(predictions: array-like, test_var: pandas.Series) -> pandas.DataFrame`
    - Computes: SSR, SSE, SST, R2, MAE, RMSE, and counts, returning a tidy DataFrame with columns `Measurement` and `value`.

Example:
```python
from wec_python import regressionMetrics
metrics = regressionMetrics.performancemetrics.regression_metrics(preds, actual)
print(metrics)
```

### modelmetrics

- **Class**: `modelmetrics.modelmetrics`
  - `regression_metrics(predictions: array-like, test_var: pandas.Series) -> tuple[SSR, SSE, SST]`
    - Returns the three sums of squares as a tuple.

## Data files

- `mtcars1.csv`, `mtcars2.csv`: Small CSVs for local experimentation in this repo.

## Versioning and imports

The package-style imports assume this repository is available as `wec_python` on your `PYTHONPATH`. When working directly from the repo root, you can:

```bash
export PYTHONPATH=$(pwd):$PYTHONPATH
python -c "from wec_python import summarystats; print('ok')"
```

Or run scripts/tests from the repo root so relative imports resolve.

## Notes and caveats

- Several pandas APIs used here (`.ix`, `.append`, `DataFrame.as_matrix`) are deprecated in recent pandas versions. The examples work best with older pandas; if you are on a modern version, adapt to `.loc`, `pd.concat`, and `to_numpy()` respectively.
- Plotting requires an appropriate matplotlib backend; in headless environments set `matplotlib.use('Agg')` or save figures to files.
- The `plots.plots.boxplot` uses `x=numericvar, y=nominalvar` as currently implemented; swap if you prefer conventional semantics.
