# Disease Data Explorer

Exploratory analysis of country-level COVID-19 data using Python, pandas and matplotlib.

**My question:** Does testing more people show more COVID cases per million?

## What I found
- Peru had the highest deaths per million (6,429). Most of the other top 10 countries were European, like Bulgaria and Hungary.
- Among countries with more than 100,000 cases, Peru also had the highest fatality rate (5.2%), then Egypt and Mexico.
- Testing and cases per million have a medium link (0.56). Countries that test more may just find more cases, so this does not prove testing causes more sickness.

## What I did
- Cleaned the messy table (removed hidden newlines in column names, turned numbers with commas into real numbers)
- Made two bar charts: top 10 deaths per million, top 10 fatality rate
- Looked at missing values and dropped one column that was almost empty
- Checked the link between testing and cases with a scatter plot and correlation

## Data
The data is `Covid Live.csv`, a country-level COVID-19 table from the Kaggle dataset "COVID-19 Coronavirus Pandemic Dataset" by Aman Chauhan. It is a snapshot from around 2022, not live data.

The data files are marked "© Original Authors" on Kaggle, so I did not include them in this repository. You can download them from Kaggle: https://www.kaggle.com/datasets/whenamancodes/covid-19-coronavirus-pandemic-dataset

## Files
- `analysis.ipynb`: the full analysis with charts and notes
- `README.md`: this file

## How to run
1. Download the dataset from the Kaggle link above and unzip it
2. Copy `Covid Live.csv` into the same folder as `analysis.ipynb`
3. Install Python and the libraries: pandas, matplotlib and jupyter
4. Open `analysis.ipynb` and click Run All (it also creates `covid_clean.csv`)

## Limits
- One snapshot, not live numbers
- Fatality rate depends on how many cases a country finds
- Some columns have missing values that I left as they were
