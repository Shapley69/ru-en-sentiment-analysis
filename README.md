# Bilingual Sentiment Classification (Russian & English)

Three-class (negative / neutral / positive) sentiment classification of Russian and English
texts with a unified, reproducible scikit-learn pipeline.

> **Status:** Work in progress. This repository is being rebuilt from an earlier school project.

## Overview

- Unified label scheme: `0 = negative`, `1 = neutral`, `2 = positive`.
- One training/evaluation pipeline for both languages (TF-IDF + linear models), language-specific preprocessing.
- Honest evaluation: train / validation / test split, macro-F1, per-class and per-source metrics, error analysis.
- Public demo on Hugging Face Spaces / Streamlit Community Cloud (planned).

## Datasets

| Language | Dataset | Size | License |
|---|---|---|---|
| Russian | `sentiment_dataset.csv` — compiled from rureviews, geo, perekrestok, anime, kinopoisk, rusentiment, linis, ru-reviews-classification, sber, news, bank (hosted on Hugging Face; link TBD) | 290,458 texts | Source-dependent; see data card (TBD) |
| English | [Yelp Review Full](https://huggingface.co/datasets/Yelp/yelp_review_full) — 1–2★ negative, 3★ neutral, 4–5★ positive | 650,000 train / 50,000 test (balanced subsample planned) | Yelp Dataset Agreement (research / educational use) |
| English (out-of-domain test) | [Financial PhraseBank](https://huggingface.co/datasets/takala/financial_phrasebank), `sentences_allagree` | 2,264 texts | CC BY-NC-SA 3.0 |

Raw data is not tracked in Git. See `data/README.md`.

## Planned stack

Python 3.12, `uv`, pandas, scikit-learn, pymorphy3, nltk, Hugging Face `datasets`, Streamlit, pytest.

## Project structure

```
app/                 Streamlit demo
data/                data instructions (raw data is gitignored)
docs/                methodology, model card, figures
notebooks/           exploratory analysis
reports/             metrics, experiment logs
scripts/             download / train / evaluate entry points
src/sentiment/       reusable package code
tests/               pytest test suite
```

