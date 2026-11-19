# Local setup

The repository contains standalone notebooks rather than a shared application package. Run commands from the repository root so notebooks that use relative file names can find their input data in the same directory.

## 1. Create an environment

Use a recent Python installation and a virtual environment:

```bash
python -m venv .venv
```

Activate it with `source .venv/bin/activate` on macOS/Linux or `.\.venv\Scripts\Activate.ps1` in PowerShell.

## 2. Install the notebook tools

For a first run without a CSV, install JupyterLab and NLTK, then open [Sentiment Analysis](../Sentiment%20Analysis.ipynb).

```bash
python -m pip install jupyterlab nltk
python -m nltk.downloader vader_lexicon
```

For the rest of the collection, add the plotting and analysis packages. [Time Series Analysis](../Time%20Series%20Analysis.ipynb) also needs `yfinance` to fetch Apple prices.

```bash
python -m pip install pandas numpy matplotlib seaborn plotly scikit-learn textblob wordcloud yfinance
```

Some sentiment notebooks use NLTK's VADER lexicon and stop-word corpus. If NLTK prompts for a missing resource, run:

```bash
python -m nltk.downloader vader_lexicon stopwords
```

## 3. Add local data files where needed

Several notebooks load a CSV by a bare file name, so place the matching data file in the repository root before running that notebook. The [dataset notes](datasets.md) list the exact file names referenced in the code. Two notebooks load their data directly from a public URL and therefore need network access when they are executed.

## 4. Open a notebook

```bash
jupyter lab
```

Open one notebook at a time, select the virtual-environment kernel, and run cells from top to bottom. The notebooks are independent; results can vary if an upstream URL changes or if a local data file differs from the data originally used.
