# Does the Michelin Guide favour European cuisine?

**Team Data Gourmets** · DSA 101 Introduction to Data Science, Fall 2026
İsa Deniz Kılıç · Gökhan Salih Karakaş · Ahmet Efe Karataş

We test whether French and European restaurants win 2–3 Michelin stars more often than Asian restaurants **in the same city and price tier**, using 2,817 restaurants in 17 cities.

**Main result:** Mantel–Haenszel odds ratio **1.23 (95% CI 0.84–1.80, p = 0.29)**. Exact 1:1 matching: **+1.0 points (−1.3 to +3.5), McNemar p = 0.47**. No clear evidence of a European advantage. A possible edge in the \$\$\$\$ tier (OR 1.61, 1.06–2.45, p = 0.025) does not survive a Bonferroni correction.

## Files

| File | What it is |
|---|---|
| `michelin_analysis.ipynb` | The full analysis. Reproduces every number, table and figure in the paper. |
| `michelin_my_maps.csv` | Data: Kaggle *Michelin Guide Restaurants* (ngshiheng), public domain, downloaded October 2026. |
| `relabel_check.csv` | Our hand check of 30 relabelled restaurants (26 correct). |
| `fig_main.png`, `fig_forest.png` | The two figures in the paper (written by the notebook). |
| `paper/` | The paper PDF and its LaTeX source (IEEE conference template). |
| `requirements.txt` | Python package versions used. |

## How to reproduce

```bash
pip install -r requirements.txt
jupyter nbconvert --to notebook --execute michelin_analysis.ipynb --output michelin_analysis.ipynb
```

Or open the notebook in Jupyter or Google Colab, put the two CSV files in the same folder, and choose **Restart & Run All**. A full run takes about one minute. All random steps use fixed seeds (42 for matching and bootstrap, 0–199 for the seed check, 7 for the hand-check sample).

## Data source

ngshiheng, *Michelin Guide Restaurants*, Kaggle: https://www.kaggle.com/datasets/ngshiheng/michelin-guide-restaurants-2021 (public domain). The dataset is updated over time; our copy has guide entries up to 2026.

## AI use

We used Claude (Anthropic) to help write and debug the code and to draft the slides and paper. We checked every number against the notebook output.
