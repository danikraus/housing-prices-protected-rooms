# Housing Prices and Protected Rooms

An economics seminar project on whether the price-per-square-meter gap between apartments with and without a protected room (mamad) changed around October 7, 2023.

## Analysis

- Estimate the association between log price per square meter, protected-room status and the post–October 7 period, controlling for apartment age and floor area.
- Compare a pooled model with regional subsets and use HC3 robust standard errors.
- Run a pre-period placebo check using July 1, 2023 as the comparison date.
- Plot the price-per-square-meter gaps in Rishon LeZion and the share of transactions with protected rooms across all five cities.

The specification estimates changes in an observed price gap. It does not establish a causal effect.

## Reproduce the demonstration

Python 3.12 is recommended. From the repository root, run:

```bash
python -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
python -m notebook
```

Open [housing_prices_analysis.ipynb](housing_prices_analysis.ipynb) and run all cells from the start. The notebook reads [sample_housing_transactions.csv](sample_housing_transactions.csv), which contains 360 synthetic records. The original seminar data are not distributed here. All estimates produced with the sample demonstrate the workflow only.

Set HOUSING_DATA_PATH before launching Jupyter to point to a compatible CSV you have permission to use. The notebook expects ISO-format sale dates and the eight columns listed in the sample CSV.
