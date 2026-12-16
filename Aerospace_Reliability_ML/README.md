# Aerospace Engine Remaining Useful Life (RUL) Prediction

A machine-learning and Power BI portfolio project using the **NASA C-MAPSS FD001 turbofan engine degradation dataset** to estimate remaining useful life (RUL) and explore engine sensor behaviour.

> **Scope note:** This is an educational predictive-maintenance project based on the public NASA C-MAPSS simulated dataset. It does not use Pratt & Whitney or any other manufacturer's proprietary engine data. Sensor channels are treated as dataset features; they are not assigned physical component meanings unless independently verified.

## Project objectives

- Prepare and explore multivariate engine sensor time-series data.
- Derive RUL targets from engine operating cycles.
- Train and compare Linear Regression, Ridge Regression, and Lasso Regression models.
- Evaluate predictions using MAE, RMSE, and R².
- Examine model coefficients as predictive feature associations.
- Build a Power BI dashboard for fleet-level and engine-level analysis.

## Dataset

**NASA C-MAPSS FD001** contains simulated run-to-failure turbofan engine data.

Files used:

- `train_FD001.txt`
- `test_FD001.txt`
- `RUL_FD001.txt`

The FD001 training file contains 20,631 rows and 100 engines; the test file contains 13,096 rows and 100 engines. Each observation includes an engine identifier, operating cycle, three operational settings, and 21 sensor measurements.

Dataset source: [NASA Prognostics Data Repository – C-MAPSS](https://www.nasa.gov/intelligent-systems-division/discovery-and-systems-health/pcoe/pcoe-data-set-repository/)

A commonly used public mirror is also available at [CMAPSSData on GitHub](https://github.com/SumantMalekar/CMAPSSData).

## Workflow

1. **Data ingestion** – load the FD001 train, test, and RUL files.
2. **Preprocessing** – assign column names, inspect data, and identify near-constant features.
3. **RUL target engineering** – calculate training RUL from each engine's final observed cycle and apply the chosen RUL cap.
4. **Validation** – split by engine ID rather than randomly splitting individual rows, reducing engine-level data leakage.
5. **Model training** – fit Linear Regression, Ridge Regression, and Lasso Regression pipelines with feature scaling.
6. **Evaluation** – compare MAE, RMSE, and R²; select the model using validation performance before final test evaluation.
7. **Interpretation** – inspect standardised model coefficients as predictive associations, not proof of causal failure mechanisms.
8. **Visualisation** – explore model results and sensor histories in Power BI.

## Models

| Model | Purpose |
|---|---|
| Linear Regression | Baseline regression model |
| Ridge Regression | Linear model with L2 regularisation |
| Lasso Regression | Linear model with L1 regularisation and potential coefficient shrinkage |

No model-performance values are stated here; add the measured validation and test results from the completed notebook rather than using illustrative numbers.

## Live Power BI dashboard

[Open the interactive Power BI report](https://app.powerbi.com/groups/me/reports/caf83a9b-f796-4d8d-b7c5-dc550fa33e9e/f6ed61864acdc2b05bac?experience=power-bi)

Access may require signing in with an account that has permission to view the report.

## Power BI dashboard

The report is organised into these analysis pages:

1. **Fleet Reliability Overview** – fleet KPIs and RUL distribution.
2. **Model Performance** – comparison of regression model metrics.
3. **Sensor Insights** – coefficient-based feature importance and sensor associations.
4. **Engine-Level Analysis** – selected-engine RUL comparison and sensor trends.
5. **Reliability Engineering Insights** – fleet risk screening and engineering interpretation (include this page once completed).

The dashboard is intended as a decision-support and learning tool. A low predicted RUL is a reason for further investigation, not a confirmed failure or an automatic maintenance/removal instruction.

## Repository structure

```text
Aerospace_Reliability_ML/
├── README.md
├── data/
│   └── README.md
├── notebooks/
│   └── Reliability_Regression.ipynb
├── outputs/
│   ├── engine_predictions.csv
│   ├── model_comparison.csv
│   ├── sensor_importance.csv
│   ├── engine_sensor_data.csv
│   └── engine_summary.csv
└── power_bi/
    └── Aerospace_Reliability_Dashboard.pbix
```

The tree above is the recommended layout. Add the notebook, exported CSVs, and Power BI file after verifying that each is the final version. The raw dataset is not included in this repository by default; follow the dataset source link above to obtain it.

## Tools and technologies

- Python
- pandas and NumPy
- scikit-learn
- Google Colab / Jupyter Notebook
- Power BI Desktop
- Git and GitHub

## How to run

1. Download the three FD001 dataset files from the source linked above.
2. Place them in the notebook's expected data location, or update the notebook paths.
3. Open `notebooks/Reliability_Regression.ipynb` in Google Colab or Jupyter.
4. Run the notebook cells in order to preprocess the data, train models, evaluate results, and export the CSV outputs.
5. Open the `.pbix` file in Power BI Desktop and refresh the data sources if prompted. Update file paths to match your local folders.

## Limitations

- C-MAPSS is a simulated benchmark dataset and does not represent a live operational fleet.
- FD001 represents a specific simulated operating condition and fault setting; results should not be generalised automatically to other engine types or operating environments.
- Model coefficients indicate associations within the fitted model; they do not establish physical causation or root cause.
- RUL predictions have uncertainty and should be interpreted with validation results, engineering evidence, and maintenance context.
- This project does not calculate LRU MTBUR or predict actual unscheduled removals.

## Author

**Subhojeet Sinha**

GitHub: [Subhojeet800](https://github.com/Subhojeet800)
