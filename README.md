# Nifty 100 company financials

Choose a company, inspect its financial statements, and compare its ratios with those of its peers. The project loads financial workbooks into SQLite and exposes the results through a dashboard and a Python API.

## Start with the data

The [raw files](data/raw) contain company information, balance sheets, profit and loss statements, and cash flows. The [analyst guide](docs/analyst_guide.pdf) introduces the analysis. [ratios.py](src/analytics/ratios.py) shows how the financial measures are calculated.

## Open the dashboard

Use Python 3.10 or later. From the repository root, install dependencies and build the database. The commands below use the project's [Makefile](Makefile) and require Make.

```sh
python -m pip install -r requirements.txt
make load ratios cagr peer
make api
```

Leave the API running. In another terminal in the same environment, run `make dashboard` and open the Streamlit URL. The [environment template](.env.template) documents local configuration.

## Follow a company through the pipeline

The [loader](src/etl/loader.py) reads the statements, the [validator](src/etl/validator.py) checks the records, and the [analytics modules](src/analytics) calculate ratios, screen companies, and compare peers. The [API routes](src/api/routers) expose those results to the dashboard.

The [financial ratios workbook](data/supporting/financial_ratios.xlsx) gives a spreadsheet view of the measures. The project uses Python, pandas, SQLite, FastAPI and Streamlit.
