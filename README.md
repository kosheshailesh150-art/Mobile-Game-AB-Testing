# Mobile Game A/B Testing & Player Retention Analysis

An internship-level statistics project analyzing the effect of moving a game gate from level 30 to level 40 on player retention.

## Dataset
[Cookie Cats A/B Testing](https://www.kaggle.com/datasets/mursideyarkin/mobile-games-ab-testing-cookie-cats). Download separately and place `cookie_cats.csv` in `data/`. No dataset is bundled. If you use another dataset, adapt the column names, group labels and experimental assumptions, not just the path.

## Setup (Windows PowerShell)
```powershell
python -m venv venv
.\venv\Scripts\Activate.ps1
pip install -r requirements.txt
```
Open `notebooks/retention_analysis.ipynb` in VS Code, select the venv kernel, and run cells in order. The relative CSV path assumes the notebook directory is the working directory. Change the path if your environment differs.

## Analysis
Data quality, allocation checks, EDA, retention rates, two-proportion Z-tests, bootstrap confidence intervals, effect size and rollout recommendation. Day 7 is the primary outcome; 50:50 allocation is an assumption to verify.

## Results
Run the notebook with the real dataset and complete the report before publishing. No measured findings are claimed in this starter project.
