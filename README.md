# Airline Passenger Survey — Behavioral Analysis ✈️

**An exploratory analysis of air-travel etiquette and passenger behavior from a 1,000+ respondent survey — what fliers consider rude, how behavior varies by demographics, and what it means for airline experience design.**

![Python](https://img.shields.io/badge/Python-3.12-blue) ![Analysis](https://img.shields.io/badge/Analysis-EDA%20%2B%20Survey-orange) [![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)

---

## 💼 Why this matters
Airlines and travel brands constantly tune cabin policies (seat recline, boarding, baggage) against passengers' *social* expectations. This project mines a public flying-etiquette survey to quantify those norms and how they differ across **age, income, education, and gender** — the kind of segmentation that informs customer-experience and policy decisions.

## 📊 Dataset
[FiveThirtyEight Flying-Etiquette Survey](https://github.com/fivethirtyeight/data/tree/master/flying-etiquette-survey) — `data/flying_etiquette.csv` (bundled): **1,040 respondents × 27 questions** on behaviors and attitudes (reclining seats, armrest use, waking a neighbor, bringing a baby, seat-switching), plus demographics (age band, household income, education, gender, region).

## 🔬 Methodology
- **Cleaning & preparation** — standardized messy free-text categories, handled non-responses, and applied **KNN imputation** for missing survey answers.
- **Behavioral EDA** — `crosstab`-driven analysis of each behavior against demographic segments, with readable wrapped-label bar charts and proportion comparisons.
- **Interpretation** — translated response patterns into plain-language behavioral insights (e.g., how perceived rudeness of reclining or seat-switching varies by age and income).

## 📈 What the analysis shows
- Clear demographic gradients in tolerance for common in-flight behaviors (reclining, switching seats, waking a seatmate).
- Education and income segments differ systematically in what they rate as "rude," useful for tailoring communication and cabin policy.
- The notebook ([`notebooks/airline_survey.ipynb`](notebooks/airline_survey.ipynb)) runs end-to-end and produces the full set of cross-tabulated visualizations.

> This is a **behavioral / survey-analytics** project — the emphasis is rigorous EDA, data cleaning, and clear visual storytelling rather than predictive modeling.

## ▶️ How to run
```bash
pip install -r requirements.txt
jupyter lab notebooks/airline_survey.ipynb
```

## 🛠️ Tech stack
`Python` · `pandas` (crosstab, categorical cleaning) · `scikit-learn` (KNNImputer) · `Matplotlib` · `Seaborn`

## 🚀 Future improvements
- A composite "etiquette-strictness" score per respondent + clustering into traveler personas.
- Chi-square tests to formally confirm which behavior↔demographic associations are significant.

---
*Academic project (DAV 5400, Project 3), cleaned to run end-to-end. Survey data © FiveThirtyEight (CC BY 4.0).*
