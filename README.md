# Cookie Cats A/B Test (Real Data)

Analysis of the real Cookie Cats mobile game A/B test: does moving the first gate from level 30 to level 40 change player retention?

> 📌 **Note:** My [Towards Data Science](https://towardsdatascience.com/ab-testing-explained-three-methods-one-082-point-retention-drop/) and [Medium](https://medium.com/@mansibramta12/learning-a-b-testing-with-a-mobile-game-a-complete-walkthrough-cf233d437ac2) articles are based on a **synthetic version** of this dataset. This repo uses the **real data**.
>
> - 📓 Real-data analysis: [Kaggle notebook](https://www.kaggle.com/code/mansibramta/ab-testing/notebook)
> - 🧪 Synthetic data version: [cookie-cats-synthetic-ab-test](https://github.com/MansiBramta/cookie-cats-synthetic-ab-test)

| Resource | Link |
|---|---|
| Dataset (Kaggle) | [Mobile Games A/B Testing: Cookie Cats](https://www.kaggle.com/datasets/mursideyarkin/mobile-games-ab-testing-cookie-cats) |
| Kaggle notebook (real data) | [A/B Testing notebook](https://www.kaggle.com/code/mansibramta/ab-testing/notebook) |
| Towards Data Science article (synthetic data) | [A/B Testing Explained: Three Methods, One 0.82-Point Retention Drop](https://towardsdatascience.com/ab-testing-explained-three-methods-one-082-point-retention-drop/) |
| Medium article (synthetic data) | [Learning A/B Testing With a Mobile Game: A Complete Walkthrough](https://medium.com/@mansibramta12/learning-a-b-testing-with-a-mobile-game-a-complete-walkthrough-cf233d437ac2) |
| Synthetic data repo | [cookie-cats-synthetic-ab-test](https://github.com/MansiBramta/cookie-cats-synthetic-ab-test) |
| LinkedIn | [Mansi Bramta](https://www.linkedin.com/in/mansi-bramta-65358741b) |

## About the data

The dataset has 90,189 rows and 5 columns, collected over 14 days:

| Column | Meaning |
|---|---|
| `userid` | Unique player ID |
| `version` | `gate_30` (gate at level 30) or `gate_40` (gate at level 40) |
| `sum_gamerounds` | Game rounds played in the first 14 days |
| `retention_1` | Did the player come back 1 day after installing? (True/False) |
| `retention_7` | Did the player come back 7 days after installing? (True/False) |

Download it from [Kaggle](https://www.kaggle.com/datasets/mursideyarkin/mobile-games-ab-testing-cookie-cats). Please check the licence on the Kaggle page before reusing the data.

## Key results

- **Primary metric (7-day retention):** 19.02% with gate_30 vs 18.20% with gate_40, a drop of 0.82 points
- **Significance:** p = 0.0016 (z-test, chi-square and logistic regression all agree)
- **Bootstrap 95% CI:** the true drop is between 0.32 and 1.33 points
- **Bayesian test:** 99.9% probability that gate_40 has lower 7-day retention
- **Secondary metrics:** 1-day retention (p = 0.074) and game rounds (p = 0.051) showed no significant difference
- **Decision:** keep the gate at level 30
- **Caveats:** mild imbalance in group sizes (p = 0.0086), no revenue data, only 14 days of behaviour

## What the analysis covers

- Data quality checks
- Sample ratio mismatch (SRM) checks: binomial, chi-square, z-test, G-test and Bayesian
- Outlier detection and removal (one player with 49,854 rounds)
- Retention comparison: z-test, chi-square and logistic regression
- Bootstrap confidence interval for the retention gap
- Bayesian A/B test (Beta-Binomial)
- Game rounds: Mann-Whitney U test
- Power analysis

## Files

| File | What it is |
|---|---|
| `cookie_cats_ab_test.ipynb` | The full analysis notebook |
| `cookie_cats_ab_test.md` | Written walkthrough of the analysis |
| `requirements.txt` | Python libraries needed |

## How to run it

1. Download the dataset from [Kaggle](https://www.kaggle.com/datasets/mursideyarkin/mobile-games-ab-testing-cookie-cats) and put the CSV in the same folder as the notebook.
2. Install the libraries:
   ```
   pip install -r requirements.txt
   ```
3. Open the notebook in Jupyter or VS Code and run all cells.

## Author

Mansi Bramta · [LinkedIn](https://www.linkedin.com/in/mansi-bramta-65358741b)
