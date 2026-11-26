# Reproducibility notes

These notebooks are learning examples that depend on a mixture of local CSV files, public URLs, and packages installed in the active Python environment. A result is only reproducible when those inputs are recorded alongside it.

## Before running

- Start from a fresh kernel so variables from an earlier experiment do not affect the result.
- Record the notebook name and the local dataset file used. The required file names are listed in [dataset notes](datasets.md).
- For a URL-based input, record the download date and the URL. Remote content can change or become unavailable.
- Capture the Python and package versions used for the session:

  ```bash
  python --version
  python -m pip freeze
  ```

## While exploring

- Keep experiments that alter data cleaning, feature selection, or model settings in a copy of the original notebook.
- Preserve source data separately from notebook outputs. Only add a dataset to version control when its license and any privacy obligations allow it.
- When a notebook uses an external corpus such as NLTK VADER or stop words, record the resource name and download date as well as the Python packages.

## When a rerun changes the date range

[Time Series Analysis](../Time%20Series%20Analysis.ipynb) requests the last 720 calendar days of AAPL prices. The custom line chart zooms to July through December 2021. When those intervals no longer overlap, the chart looks empty even if the download succeeded.

Check `data.index.min()` and `data.index.max()` after the download. Remove `range_x` to display all available dates, or set it to `[data.index.min(), data.index.max()]`. To study the original period, set `start_date = "2021-07-01"` and `end_date = "2022-01-01"` before `yf.download` in a copy of the notebook.

[EDA](../EDA.ipynb) also uses the clock. It subtracts each car's `Year` from `date.today().year`. Record the reference year alongside any chart of `Car_Age` so you can reproduce it from the same CSV next year.
