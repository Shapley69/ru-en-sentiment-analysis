# Data

Raw data is **not** tracked in Git. Files live in `data/raw/`:

- `data/raw/sentiment_dataset.csv` — Russian 3-class dataset (290,458 rows; columns: `text`, `label`, `src`).
  Source: Hugging Face dataset repository (link TBD after upload).
- English data (`Yelp/yelp_review_full`) and the out-of-domain test set (`takala/financial_phrasebank`)
  will be downloaded from Hugging Face by `scripts/download_data.py` (planned).

Label scheme: `0 = negative`, `1 = neutral`, `2 = positive` (to be verified for the Russian dataset during EDA).
