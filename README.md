# xG Modeling in Europe's Top 5 Leagues (2011-12 to 2016-17), with a Manchester United Case Study

Expected goals (xG) models trained on 227,685 shots from the Football Events dataset, plus a season-held-out finishing analysis of Manchester United (2013-14 to January 2017).

## Summary
- Task: predict the probability that a shot becomes a goal using only pre-shot information (pitch zone, body part, situation, assist method, fast break, side, league, minute).
- Models: Logistic Regression and scikit-learn HistGradientBoostingClassifier (default hyperparameters, random_state=42).
- Split: train on 2011-12 to 2014-15 (159,674 shots), test on 2015-16 to 2016-17 (68,011 shots).
- Data cleaning: removed 1,450 own-goal / unrecorded-location rows (99.2% goal rate, a text-parsing artifact). Excluded post-shot fields (shot_place, shot_outcome) to prevent leakage.

## Results (test seasons)

| Model | ROC AUC | Log Loss | Brier |
|---|---|---|---|
| Logistic Regression | 0.801 | 0.2650 | 0.0753 |
| HistGradientBoostingClassifier | 0.803 | 0.2645 | 0.0753 |

Both models are well calibrated. Balanced class weights were tested and rejected: mean predicted probability 0.393 vs. an observed goal rate of 0.103.

## Manchester United case study
Season-held-out xG, 2013-14 to January 2017: 188 goals from 180.3 xG (ratio 1.04, rank 30 of 142 teams). Differences are small and noisy; the 2016-17 season is partial.

## Limitations
- Zone-based locations only (no x/y coordinates, so no exact distance or angle).
- Premier League shot data starts in 2013-14.
- Events are parsed from text commentary and may contain errors.

## Data
Football Events by Alin Secareanu (Kaggle). Download events.csv, ginf.csv, and dictionary.txt into a data/ folder (not included in this repo).

## Run
    pip install -r requirements.txt
    jupyter notebook xg_model.ipynb

## Files
- xg_model.ipynb: full analysis (loading, EDA, preprocessing, models, diagnostics, case study)
- figures/: all plots used in the report
