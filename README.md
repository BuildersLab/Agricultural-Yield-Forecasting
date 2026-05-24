# Agricultural Yield Forecasting

![Python](https://img.shields.io/badge/Python-3.11-blue)
![License](https://img.shields.io/badge/License-MIT-green)
![Build](https://img.shields.io/badge/Build-Passing-brightgreen)
![Dataset](https://img.shields.io/badge/Dataset-Agriculture%20Dataset%20TBD-orange)
![LLM](https://img.shields.io/badge/LLM-Gemini%20API-purple)

Build an explainable machine learning agricultural yield forecasting platform for GlobalGrain Foods that predicts crop yields across countries using climate and agronomic data, assists procurement planners through an interactive dashboard, and enables early sourcing decisions to reduce supply risk and costly spot-market exposure.

Built by the BuildersLab team for Verdant Analytics.

---

## What this project does

<!-- Fill in after Week 1. Describe the problem, the system, and the output in 3 to 5 bullet points. -->

- TODO
- TODO
- TODO

## Live demo

[Agricultural-Yield-Forecasting.replit.app](#) — public, no login required

---

## Team

| Name | Role |
|---|---|
| Nafisat Ibrahim, Grace Diagone | Project Lead: delivery, stakeholder framing, demo |
| Grace Diagone, Ephrem Kadja | Data Science: EDA, feature engineering, modeling, explainability, documentation |
| Ephrem Kadja | ML Engineer: pipeline, API integration, Replit app |

---

## Quickstart

```bash
git clone https://github.com/builderslab/Agricultural-Yield-Forecasting.git
cd Agricultural-Yield-Forecasting
make setup
```

Download the dataset from URL TBD and place the files in `data/raw/`. See [docs/setup_guide.md](docs/setup_guide.md) for full instructions.

```bash
make data      # build features
make train     # train champion model
make evaluate  # print metrics report
make app       # launch dashboard
```

---

## Repo structure

```
Agricultural-Yield-Forecasting/
├── data/
│   ├── raw/                  # original files, never edited, gitignored
│   ├── processed/            # pipeline outputs, gitignored
│   └── DATA_CARD.md
├── notebooks/
│   ├── 01_eda.ipynb
│   ├── 02_feature_engineering.ipynb
│   ├── 03_modeling.ipynb
│   └── 04_explainability.ipynb
├── src/
│   ├── data_pipeline.py
│   ├── features.py
│   ├── train.py
│   ├── evaluate.py
│   ├── explain.py
│   ├── predict.py
│   ├── gemini.py             # optional: remove if not using Gemini
│   └── prompts.py            # optional: remove if not using Gemini
├── models/
│   └── MODEL_CARD.md
├── app/
│   ├── main.py
│   ├── pages/
│   ├── components/
│   └── requirements.txt
├── tests/
├── docs/
├── .github/
├── .env.example
├── Makefile
└── pyproject.toml
```

---

## Key results

> Populated after Week 8 modeling milestone

| Metric | Value |
|---|---|
| RMSE + R2, with MAPE reported per crop | TBD |
| Recall at threshold | TBD |
| Business impact | TBD |
| False positive rate | TBD |

---

## Documentation

- [Data Card](data/DATA_CARD.md)
- [Model Card](models/MODEL_CARD.md)
- [Setup Guide](docs/setup_guide.md)
- [Workflow and PR conventions](docs/workflow.md)
- [Decision log](docs/decisions.md)
- [Notion workspace](https://www.notion.so/builderslab/Agricultural-Yield-Predictor-360663a5d5d1807fa314dbfbf1af8646)
