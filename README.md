# TurbineWatch

**Which wind turbines should a maintenance team inspect first?** TurbineWatch ranks five turbines using ten-minute SCADA readings. It compares supervised models with anomaly detectors and uses SHAP to show which measurements influenced the scores.

[View the inspection ranking](reports/model_results/turbine_risk_ranking.csv) · [Explore the notebooks](notebooks) · [See the SHAP analysis](notebooks/08_shap_explainability.ipynb)

## What the results show

The dataset covers roughly 1.2 million readings but only **12 recorded faults**. Each validation fold holds out one turbine and trains on the other four. This tests how well the models transfer to a different machine.

| Model | Mean average precision across turbines |
| --- | ---: |
| Positive-rate baseline | 0.017 |
| Logistic regression | 0.035 |
| Random forest | 0.081 |
| XGBoost | 0.088 |
| **LightGBM** | **0.099** |

Performance varies substantially. LightGBM scored 0.287 on turbine 21 and 0.020 on turbine 10, below that turbine's 0.025 baseline. Pooling predictions across turbines gives a score of 0.064.

![Generator bearing temperature and ambient readings around a fault](reports/figures/02_prefault_genbearing.png)

## How the analysis works

1. **Prepare the signals.** Inspect sensor quality, clean measurements and derive lags, rolling statistics and temperature differences.
2. **Compare detectors.** Train four classifiers and compare their scores with Isolation Forest and Local Outlier Factor.
3. **Explain and prioritize.** Inspect LightGBM feature contributions and combine the three selected model scores into relative risk bands.

## Interpreting the scores

The target window starts 24 hours before the labeled event and continues through its end. A high score during a fault counts toward the metric, so these results do not establish 24 hours of advance warning. The risk bands use historical score quantiles and are not calibrated failure probabilities. Use the ranking for retrospective analysis.

## Reproduce the notebooks

Use Python 3.11. From the repository root, run the following on macOS or Linux.

```bash
python3.11 -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
python -m jupyter notebook
```

Download [CARE to Compare](https://zenodo.org/records/15846963) separately and extract Wind Farm A under `data/raw/Wind Farm A/`. Run the notebooks in numerical order with the kernel working directory set to `notebooks/`. The reports are included so you can inspect the results before downloading the data.

| Stage | Notebooks |
| --- | --- |
| Data preparation | [01 Overview](notebooks/01_data_understanding.ipynb) · [02 Exploration](notebooks/02_eda.ipynb) · [03 Cleaning](notebooks/03_data_cleaning.ipynb) |
| Modeling | [04 Features](notebooks/04_feature_engineering.ipynb) · [05 Validation](notebooks/05_target_and_temporal_validation.ipynb) · [06 Classification](notebooks/06_classification.ipynb) |
| Interpretation | [07 Anomaly detection](notebooks/07_anomaly_detection.ipynb) · [08 SHAP](notebooks/08_shap_explainability.ipynb) · [09 Risk scoring](notebooks/09_risk_scoring.ipynb) |

## Repository owner

[Shubham Chatterjee](https://github.com/im-shubhamm) owns and maintains this repository. Contributions include documentation and dependency setup.

The notebooks and recorded results come from an [upstream snapshot](https://github.com/AayushAswal27/wind-turbine-predictive-maintenance/tree/c72100728754c187b87c7b969c409a5588d6f864), used with permission. Dataset terms are available on the linked Zenodo record.
