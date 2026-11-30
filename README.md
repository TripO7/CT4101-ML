# Using Sensor Measurements to Predict NOx Emissions from a Gas Turbine

## Repo Link
https://github.com/TripO7/CT4101-ML

## Research Question
Using trained models and sensor measurements, how accurately can we predict the hourly NOx emissions from a gas turbine, and how well do these models perform on later, unseen years (the 2014–2015 test set)? (Regression)

## Training & Test split
Training: 2011–2013 (22,191 rows), test: 2014–2015 (14,542 rows). Models are compared and tuned using two forward-chaining folds inside the training years (train 2011, validate 2012; train 2011–2012, validate 2013). Settings were frozen before the test years were used, once, in notebook 03.

## Main results
- CV: gradient boosting (GB) and Network A tied best (MAE 4.75 mg/m³ vs baseline 8.15). GB was selected on RMSE, R² and having no seed dependence.
- Test (2014–2015): GB MAE 10.95 (baseline 11.91). Every model overpredicted by about 6–11 mg/m³ because NOx dropped by about 10 mg/m³ in the test years (drift). Linear regression did best on the test years (8.24) but was not selected, as selection was done on CV only.

## Folder structure
- `data/`: CSV files and data README (source, licence, citation)
- `notebooks/`: 01_data_audit_and_baseline.ipynb, 02_model_comparison.ipynb, 03_final_evaluation.ipynb
- `outputs/`: tables and figures written by notebooks 02 and 03
- `reports/`: final report

## Data
Source, citation, licence and collection details are in `data/README.md`.

## Setup
Tested with Python 3.14.7 on Windows (Intel Core i5-1135G7 laptop, no GPU).

```bash
python -m venv .venv
# Windows:      .venv\Scripts\activate
# macOS/Linux:  source .venv/bin/activate
pip install -r requirements.txt
```

## Run instructions
Run the notebooks in order, each with Kernel → Restart & Run All:
1. `01_data_audit_and_baseline.ipynb`: data audit, train/test split, CV folds and baseline results.
2. `02_model_comparison.ipynb`: tunes and compares linear regression, random forest, gradient boosting and two neural networks on the CV folds. Saves `results.csv`, `gb_residuals_2013.png` and `gb_error_by_nox_range_2013.csv` to `outputs/`.
3. `03_final_evaluation.ipynb`: refits the frozen models on 2011–2013 and scores them once on 2014–2015. Needs `outputs/results.csv` from notebook 02. Saves the test results, error analysis tables, actual-vs-predicted plot and permutation importance plot to `outputs/`.

## Notes
- Accuracy results are identical on every run (`random_state=42`; GB and linear regression are deterministic). Training times vary a lot between runs on the test laptop, so they were not used to compare models.
- Notebook 03 shows a ConvergenceWarning for Network A (it reaches its 500-epoch limit on the full training data). This is expected and discussed in the report.