# Notebook guide

Use the notebook index in the root README to locate a topic, then choose an example based on the kind of analysis you want to practice.

## By learning goal

| Goal | Notebooks to explore |
| --- | --- |
| Explore and describe tabular data | `EDA.ipynb`, `Birth Rate Analysis.ipynb`, `Financial Budget Analysis.ipynb` |
| Build visual narratives | `Covid-19 Impacts Analysis .ipynb`, `Performance Analysis.ipynb`, `Smartwatch Data Analysis.ipynb`, `Time Series Analysis.ipynb` |
| Work with reviews or text | `Amazon Alexa Reviews Sentiment Analysis.ipynb`, `Google Play Store Sentiment Analysis.ipynb`, `Sentiment Analysis.ipynb`, `Twitter Sentiment Analysis.ipynb` |
| Explore media or social-platform data | `Instagram Reach Analysis.ipynb`, `Netflix Data Analysis.ipynb` |
| Try an introductory predictive model | `Social Media Ads Classification.ipynb`, `Twitter Sentiment Analysis.ipynb`, `Instagram Reach Analysis.ipynb` |

The notebook names and imported libraries are the source for this grouping; they do not imply that the examples are comparable benchmarks.

## A reliable execution order

1. Start from a clean kernel and open only the notebook you intend to run.
2. Read the first import and data-loading cells before executing them. Confirm that any file named in the code is present in the repository root or that a remote URL is reachable.
3. Run cells in order. Several notebooks define variables in earlier cells that later plotting or modeling cells rely on.
4. If a library or NLTK resource is missing, install or download it in the virtual environment described in [local setup](getting-started.md), then restart the kernel.
5. Keep exploratory changes in a copy of the notebook so the original example remains easy to revisit.

## Interpreting output

Charts and simple model metrics are generated from the data available at run time. Treat them as exercises in analysis workflow, not as claims that generalize to new populations, current markets, or real-world decisions.
