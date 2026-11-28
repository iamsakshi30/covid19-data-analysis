# COVID-19 Data Analysis

Exploratory analysis of a country-level COVID-19 dataset using Python, pandas and matplotlib, with an interactive Streamlit dashboard.

## What this project does

- Loads and cleans a dataset of 187 countries (confirmed cases, deaths, recoveries, weekly change, WHO region)
- Finds the countries with the most confirmed cases
- Compares death rates across countries and WHO regions
- Identifies the countries with the fastest recent weekly growth

## Key findings

- The US had the most confirmed cases (about 4.3 million), followed by Brazil (about 2.4 million) and India (about 1.5 million).
- The Americas had the most cases of any WHO region (about 8.8 million), but Europe had the highest death rate (6.40 deaths per 100 confirmed cases, against 3.88 for the Americas).
- Death rate here is deaths divided by confirmed cases, so it depends on how much testing each region did and should not be read as how deadly the virus is.

## About the data

The dataset has one row per country and looks like a snapshot from around late July 2020. Its `Date` column does not hold a real date for each country (every row has a different one), so I dropped it and compared countries and regions instead of analysing trends over time. The `Deaths / 100 Recovered` column had infinite values where a country had zero recoveries, which I replaced with missing values.

## Files

- `covid_analysis.ipynb`: the analysis notebook
- `app.py`: the Streamlit dashboard
- `covid_19_dataset.csv`: the dataset

## How to run

1. Clone the repo.
2. Install the requirements: `pip install pandas matplotlib jupyter streamlit`
3. Open `covid_analysis.ipynb` in Jupyter, or run the dashboard with `streamlit run app.py`.

## Credits

The idea for this project comes from [lakshanadevi70/Covid-19-Data-Analysis](https://github.com/lakshanadevi70/Covid-19-Data-Analysis). The analysis and code in this repository are my own.
