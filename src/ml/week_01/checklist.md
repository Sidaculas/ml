# ML Week 1 — Progress Checklist

## Setup (Day 1 — 15 min)
- [x] Create and activate Python `venv`
- [x] Install packages: `jupyter`, `pandas`, `numpy`, `scikit-learn`, `matplotlib`
- [x] Initialize repo `week1` with one notebook and one `README.md`

---

## Day 1: Load and Look (~2h)
- [x] Load `hour.csv`
- [x] Check `.shape`, `.dtypes`, missing values (`.isna().sum()`), and `.describe()`
- [] Plot target (`cnt`) distribution
- [ ] Plot rentals (`cnt`) by hour of day
- [ ] Write down 3 plain-English observations in `README.md`
- [ ] **Math touch:** Compute mean, variance, and standard deviation manually in NumPy and verify they match pandas

---

## Day 2: EDA That Asks Questions (~2h)
- [ ] Plot/compare rentals by weekday vs. weekend
- [ ] Plot/compare rentals by season
- [ ] Plot/compare rentals by temperature
- [ ] Generate a correlation heatmap and identify features that move with `cnt`
- [ ] Drop `casual` and `registered` (and document why they cause target leakage)
- [ ] **Math touch:** Watch 3Blue1Brown *Essence of Linear Algebra* Ep. 1–3 at 1x speed (no coding along)

---

## Day 3: Split Properly & Build Baselines (~2h)
- [ ] Split train/test sets chronologically by time (earlier months -> train, later months -> test)
- [ ] Build Baseline 1: Always predict the training mean
- [ ] Build Baseline 2: Predict the training mean per hour of day
- [ ] Calculate and record MAE, RMSE, and R² for both baselines
- [ ] **Math touch:** Review what RMSE measures (squared errors -> mean -> square root)

---

## Day 4: First Real Model (~2h)
- [ ] One-hot encode categorical features (`season`, `weather`, etc.)
- [ ] Scale numerical features (fit scaler on train only)
- [ ] Fit `LinearRegression` in scikit-learn
- [ ] Evaluate on the time-based test set (MAE, RMSE, R²) and compare against baselines
- [ ] Print model coefficients and explain the top 3 largest ones in plain English
- [ ] **Math touch:** Watch 3Blue1Brown *Essence of Linear Algebra* Ep. 4 (matrix multiplication / `X @ w`)

---

## Day 5: Manual Prediction Inside the Box (~2h)
- [ ] Extract `coef_` (`w`) and `intercept_` (`b`) from the trained scikit-learn model
- [ ] Compute predictions manually in NumPy using `X @ w + b`
- [ ] Verify manual predictions match `model.predict()` (`np.allclose`)
- [ ] Plot predicted vs. actual `cnt` over a 1-week test window
- [ ] Note specific failure points (e.g., rush hours, holidays)

---

## Day 6: Honest Feature Engineering & Iteration (~3h)
- [ ] Add cyclical hour features (`sin` and `cos` of hour)
- [ ] Add a rush-hour binary flag
- [ ] Add a previous-day-same-hour lag feature (verify zero data leakage)
- [ ] Re-evaluate `LinearRegression` on the exact same test set after each addition
- [ ] Log every experiment and metric change in a comparison table
- [ ] Run an untuned `RandomForestRegressor` on the same test set as a Week 3 preview

---

## Day 7: Ship (~2h)
- [ ] Restart kernel and run the entire notebook cleanly from top to bottom
- [ ] Finalize `README.md` (problem, dataset, baseline vs. final metrics, 3 findings, 1 surprise)
- [ ] Commit and push everything to GitHub
- [ ] *(Optional)* Publish a short LinkedIn post: *"Week 1 of learning ML by building"*

---

## Week 1 Gate (Must Pass Before Week 2)
- [x] Repo is pushed to GitHub and the notebook runs clean top-to-bottom
- [ ] A real model beats the per-hour baseline on the test set
- [ ] Can explain without notes why time-based splitting is required and why `casual`/`registered` are leakage
- [ ] Successfully computed manual predictions via `X @ w + b` in NumPy
