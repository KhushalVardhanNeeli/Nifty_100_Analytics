# Nifty 100 Financials

How does a company’s operating margin compare with the rest of its sector? Start with the [ratios workbook](data/supporting/financial_ratios.xlsx) or open the dashboard to explore individual companies.

The [loader](src/etl/loader.py) reads financial statements from [Excel](data/raw) into SQLite. Python and pandas calculate the [ratios](src/analytics/ratios.py) and peer comparisons. FastAPI serves the data, and Streamlit provides the dashboard.

## Run locally

Use Python 3.10 or later and Make. From the repository root, run

```sh
python -m pip install -r requirements.txt
make load ratios cagr peer
make api
```

Leave the API running. In another terminal with the same environment, run `make dashboard` and open the Streamlit URL. Run `python -m pytest tests` after preparing the database.

The [analyst guide](docs/analyst_guide.pdf) covers the analysis. The [environment template](.env.template) lists the local settings.
