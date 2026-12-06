# Housing Prices and Protected Rooms

An economics seminar on how the price-per-square-meter gap between two construction-era groups changed around October 7, 2023. The project uses **1,636 apartment transactions** from Rishon LeZion, Petah Tikva, Haifa, Ashkelon and Nahariya, covering March 2023 through April 2026.

## Data and method

The [Israel Tax Authority real-estate database](https://www.gov.il/en/service/real_estate_information) is the source for the transactions in the prepared [project CSV](master_data_final_v5.csv). The `has_mamad` variable separates earlier- and later-built apartments in this sample. The study uses it as a construction-era proxy for a protected room.

The notebook fits pooled and regional regressions using log price per square meter. It controls for apartment age and floor area, uses HC3 robust standard errors, and runs a July 2023 placebo check using pre–October 7 data. Two charts show observed prices in Rishon LeZion and the mix of transactions in the five-city sample.

In the pooled model, the estimated change in the relative price per square meter was **+1.2%** (95% confidence interval **−7.0% to +10.0%**). The interval includes zero. These results describe associations within the selected sample.

## Run locally

From the repository root, using Python 3.12:

```bash
python -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
python -m notebook
```

Open [housing_prices_analysis.ipynb](housing_prices_analysis.ipynb) and run all cells. It loads the bundled transaction file by default. Use `HOUSING_DATA_PATH=sample_housing_transactions.csv` to run the same workflow on the synthetic sample.
