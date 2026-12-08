# MPs-assets

An analysis of declared assets and liabilities in Lok Sabha election affidavits for Andhra Pradesh, Bihar, and Gujarat. The project follows candidate records across the 2014, 2019, and 2024 elections, compares winners with non-winners, and examines candidates who contested again.

## Explore the dashboard

The interactive dashboard is built with Dash and Plotly. It includes:

- Asset changes among returning candidates in each state
- Candidate wealth by election result and party
- A constituency map of changes in winners’ declared assets
- Relationships between assets and candidate characteristics
- A comparison of data at different cleaning stages

## Run locally

From the repository root, create an environment and install the project dependencies:

```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install --upgrade pip
python -m pip install -r requirements.txt
```

On macOS or Linux, activate the environment with `source .venv/bin/activate` instead.

Start the dashboard:

```powershell
python dashboard_render.py
```

Then open [http://127.0.0.1:8051](http://127.0.0.1:8051). The app uses port `8051` by default and honors the `PORT` environment variable when one is set.

The dashboard reads data from the repository’s `raw/`, `interim/`, `clean/`, and `geo/` folders when it starts. Keep these folders and their expected CSV and GeoJSON files in place. The included data allows you to run the dashboard without repeating the scraping workflow.

## Project contents

| File or folder | Purpose |
| --- | --- |
| `dashboard_render.py` | Dash application and visualizations |
| `data_scraper.ipynb` | Scrapes candidate affidavit data and constituency winners |
| `OCR.ipynb` | Notebook for the OCR stage; OCR-enriched CSVs are provided in `interim/ocr_data/` |
| `data_cleaning.ipynb` | Cleans and deduplicates records, assesses missing data, and prepares analysis datasets |
| `FinalReport.ipynb` | Project report and analysis |
| `raw/` | Scraped affidavit data and normalized Lok Sabha winners |
| `interim/` | OCR-enriched, parsed, and filtered intermediate datasets |
| `clean/` | Final candidate datasets used by the dashboard |
| `geo/` | Constituency boundary data for the map |
| `data_dictionary.csv` | Descriptions of dataset fields |
| `requirements.txt` | Python dependencies |

## Notebook workflow

Open notebooks from the repository root so relative paths resolve correctly. The analysis workflow is:

1. Collect affidavit and constituency-winner data with `data_scraper.ipynb`.
2. Use the supplied OCR-enriched files for values embedded in affidavit images.
3. Run `data_cleaning.ipynb` to parse fields, remove duplicates, examine missingness, and prepare the final datasets.
4. Review the findings in `FinalReport.ipynb` or explore them in the dashboard.

Scraping relies on external websites and may need updates if their page structure changes. The supplied data files are sufficient to explore the existing analysis without scraping again.

## Data notes

Asset and liability amounts are values declared by candidates in affidavits; they are not independently audited estimates. The final dashboard data excludes records missing age, assets, or liabilities and accounts for duplicates. Candidate comparisons over time rely on the project’s `Recontester` links, and map coverage depends on matching constituency names to the included boundary data. See `data_cleaning.ipynb` for details of the cleaning steps and `data_dictionary.csv` for field descriptions.
