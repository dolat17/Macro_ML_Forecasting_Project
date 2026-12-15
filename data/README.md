# Data

All data are public. Nothing here is private or proprietary.

| Source | What | Where it comes from |
|---|---|---|
| FRED-MD (2026-10 vintage) | 122 monthly predictors | https://www.stlouisfed.org/research/economists/mccracken/fred-databases |
| FRED-QD (2026-10 vintage) | 217 usable quarterly predictors | same page as above |
| FRED API | GDPC1, CPIAUCSL, GS10, TB3MS, USREC | https://fred.stlouisfed.org (free API key) |
| FRED-MD / FRED-QD historical vintages | real-time robustness check | "Historical Vintages" zip files on the McCracken page above |

## Folder contents

- `raw/` : `2026-10-MD.csv` and `2026-10-QD.csv` exactly as downloaded.
- `processed/` : `monthly_dataset.csv`, `monthly_model.csv`, `quarterly_model.csv` (model-ready data built by the notebook).

The historical vintage zip files are large, so they are **not** committed. Download them from the link above and set the folder path in the notebook if you want to rerun the real-time section.

## API key

The notebook reads the FRED key from Colab Secrets under the name `FRED_API_KEY`. The key is never stored in this repo.
