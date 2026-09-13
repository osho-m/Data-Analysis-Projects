# Dataset notes

Local data files are not stored in this repository. This page records the literal file names and URLs referenced by the current notebook code so a reader can prepare the right input before execution. File names are case- and space-sensitive on many systems.

| Notebook | Input referenced in code | Notes |
| --- | --- | --- |
| `Amazon Alexa Reviews Sentiment Analysis.ipynb` | `https://raw.githubusercontent.com/amankharwal/Website-data/master/amazon_alexa.tsv` | Loaded remotely as a tab-separated file. |
| `Birth Rate Analysis.ipynb` | `births.csv` | Place in the repository root. |
| `Covid-19 Impacts Analysis .ipynb` | `raw_data.csv`, `transformed_data.csv` | Both files are read from the repository root. |
| `EDA.ipynb` | `used_cars_data.csv` | Place in the repository root. |
| `Financial Budget Analysis.ipynb` | `India_budget_2021.csv` | Place in the repository root. |
| `Google Play Store Sentiment Analysis.ipynb` | `user_reviews.csv` | The VADER cells read `Translated_Review`. The scatter plot also uses `Sentiment_Polarity`, `Sentiment_Subjectivity` and `Sentiment`. |
| `Instagram Reach Analysis.ipynb` | `Instagram.csv` | Loaded with Latin-1 encoding. |
| `Netflix Data Analysis.ipynb` | `netflix_titles.csv` | Place in the repository root. |
| `Performance Analysis.ipynb` | `ViratKohli.csv` | Place in the repository root. |
| `Smartwatch Data Analysis.ipynb` | `daily activity.csv` | The name includes a space. |
| `Social Media Ads Classification.ipynb` | `social.csv` | The two features are `Age` and `EstimatedSalary`. The target is `Purchased`. |
| `Twitter Sentiment Analysis.ipynb` | `https://raw.githubusercontent.com/amankharwal/Website-data/master/twitter.csv` | Loaded remotely. |

`Sentiment Analysis.ipynb` takes text at a prompt. `Time Series Analysis.ipynb` downloads AAPL prices using `yfinance`. Neither needs a local CSV.

## Check the ad data before plotting

Run this in the notebook directory to catch a wrong delimiter or a mismatched export before loading all the rows.

```python
import pandas as pd

columns = pd.read_csv("social.csv", nrows=0).columns
missing = {"Age", "EstimatedSalary", "Purchased"}.difference(columns)
if missing:
    print("Missing columns", sorted(missing))
    print("Headers found", columns.tolist())
```

When sourcing any of the local datasets, check the original provider's license, update policy, and permitted use before redistributing it or using it beyond personal learning.
