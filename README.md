# Forest Fires - Module 3 Independent Project

Regression (Linear, Ridge, Lasso) and classification (Logistic Regression) on the UCI Forest Fires dataset, following the CRISP-DM methodology.

- **Notebook:** `Module3_Forest_Fires_IP.ipynb`
- **Data:** [UCI Forest Fires](https://archive.ics.uci.edu/dataset/162/forest+fires), loaded with `ucimlrepo` (falls back to a local `forestfires.csv` if offline)

## Key findings
- A `log1p` transform of `area` clearly improves the regression (residual skew 11.5 to 1.2; MAE 15.0 to 7.6 ha).
- No regression model beats the mean-only model under cross-validation; Ridge is the most stable.
- Logistic regression (median threshold) performs near chance (CV AUC about 0.51).

## Run it
```bash
pip install -r requirements.txt
jupyter notebook Module3_Forest_Fires_IP.ipynb
```

## Citation
P. Cortez and A. Morais. A Data Mining Approach to Predict Forest Fires using Meteorological Data. EPIA 2007, pp. 512-523.
