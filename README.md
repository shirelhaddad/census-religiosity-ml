<!-- Drafted with GenAI (Claude). Course rule: review it and rewrite in your own words, or mark AI text. -->
# Religiosity of Israeli Neighbourhoods from Census Data

Course project, Data Mining / Advanced Topics in Machine Learning, 2026.
**Team:** Einav Yinon, Shirel Haddad

**Status:** project proposal stage.

## Research question

Can the religious character of a neighbourhood (secular, traditional, religious, Haredi) be identified from its socio-demographic profile alone?

## Data

| | |
|---|---|
| Source | [Israel 2022 Census: selected data by localities and statistical areas (data.gov.il)](https://data.gov.il/he/datasets/lamas/2022) |
| File | `data/raw/census_2022_localities_statareas.csv` |
| Rows | Localities and statistical areas in Israel |
| Columns | 60: age, marriage and fertility, education, employment and wages, households, cars and computers |
| Target | `hh_MidatDatiyut`: household religiosity (secular, traditional, religious / very religious, Haredi) |

## Planned work

**Classification:** predict the religiosity class of each area, comparing five models:
Logistic Regression, K-Nearest Neighbors, Random Forest, Gradient Boosting, Multi-Layer Perceptron.

**Unsupervised analysis:** cluster the areas without labels, comparing three algorithms:
K-means, Agglomerative clustering, Gaussian Mixture Model.

## Repository structure

```
census-religiosity-ml/
├── data/raw/      original file from data.gov.il
├── notebooks/     analysis notebooks
├── src/           shared Python code
├── figures/       plots
├── reports/       proposal and final report (PDF)
├── requirements.txt
└── README.md
```

## GenAI use

Code written or edited with GenAI is marked with `### CODE BY CLAUDE ###` ... `####`, as the course requires.
