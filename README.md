# Extreme Event Warning System

**AI-Powered Early Warning System for Compound Extreme Events (Heatwaves and Droughts) using Multivariate Anomaly Detection**

K. J. Somaiya Institute of Technology, Department of Artificial Intelligence and Data Science, Project-Based Learning 2026-27 (Semester V).

**Team:** Hetvi Mehta, Jahnvi Patel, Mittal Patel | **Guide:** Prof. Sheetal Jagtap

**Live dashboard:** https://pbl-project.streamlit.app

> **Disclaimer:** This is an academic decision-support prototype built on historical data. Event labels are project-defined percentile thresholds, not official IMD declarations. Outputs are research estimates and do not replace IMD warnings.

## Overview

The system predicts heatwaves, dry days (a drought proxy) and compound heatwave-drought events **seven days ahead** for 12 Indian locations: Ahmedabad, Bengaluru, Chennai, Delhi, Guwahati, Hyderabad, Jaipur, Kolkata, Lucknow, Mumbai, Pune and Srinagar.

It merges 27 years (1997-2023) of IMD, NASA POWER and NOAA ONI data into 118,332 daily location records, trains and compares three classifiers under a chronological split, adds multivariate anomaly detection and SHAP explanations, and presents the results in a Streamlit dashboard.

## Method in brief

| Step | Details |
|---|---|
| Data | IMD gridded daily max temperature; NASA POWER humidity, rainfall, wind, pressure and solar radiation; NOAA ONI (assigned to the month after each season ends) |
| Labels | Location-specific percentiles from the 1997-2023 record. Heatwave: TMAX at or above the 90th percentile. Dry day: rainfall and relative humidity both at or below their 20th percentiles. Compound: heatwave and dry day on the same day |
| Targets | Each label shifted back 7 days per location, giving 118,248 labelled rows |
| Features | 12: TMAX, RH2M, PRECTOTCORR, WS10M, PS, ALLSKY_SFC_SW_DWN, ONI, month, day of year, and 7-day rolling TMAX mean, rainfall total and humidity mean |
| Models | Random Forest (150 trees, balanced class weights), Decision Tree, linear SVM |
| Validation | Chronological split: train 1997-2019 (100,800 rows), test 2020-2023 (17,448 rows) |
| Anomaly detection | Mean absolute z-score of 7 variables. Below 1.5 Normal, 1.5 to 2.0 Unusual, 2.0 or above Extreme Anomaly. A 30-day pattern score applies the same method to trailing 30-day means |
| Explainability | SHAP TreeExplainer on the Random Forest models |

## Results (test period 2020-2023)

| Event | Model | Accuracy | Precision | Recall | F1 |
|---|---|---|---|---|---|
| Heatwave | **Random Forest** | 0.901 | 0.464 | 0.487 | **0.475** |
| Heatwave | Decision Tree | 0.886 | 0.367 | 0.335 | 0.350 |
| Heatwave | SVM | 0.778 | 0.264 | 0.793 | 0.396 |
| Drought | **Random Forest** | 0.882 | 0.420 | 0.716 | **0.529** |
| Drought | Decision Tree | 0.864 | 0.322 | 0.424 | 0.366 |
| Drought | SVM | 0.766 | 0.260 | 0.830 | 0.396 |
| Compound | Random Forest (default, 0.50 threshold) | 0.968 | 0.302 | 0.182 | 0.227 |
| Compound | Decision Tree | 0.958 | 0.167 | 0.149 | 0.158 |
| Compound | SVM | 0.825 | 0.114 | 0.838 | 0.201 |

Full values are in `results/model_comparison.csv`.

**Compound events are the hard case.** They make up 3.5% of labelled rows (2.6% of test rows), and accuracy is misleading because a model that never predicts an event scores 0.974. The dashboard uses a recall-oriented Random Forest (minimum leaf size 5, warning threshold 0.45). On the test years it detects 306 of 457 compound days (recall 0.670) at precision 0.203 and F1 0.312, with about four false alarms per detection.

**Baseline caveat.** A same-day persistence baseline scores F1 0.452 (heatwave), 0.469 (dry day) and 0.291 (compound), so the Random Forest improves on it only narrowly for heatwave and dry days. See the research paper for the full analysis.

## Project structure

```
src/        data download, processing, labelling, training, prediction, dashboard
data/raw/   NASA POWER city files, IMD temperature (GRD + extracted CSV), NOAA ONI
data/processed/  combined, ML-ready and event-labelled datasets
results/    trained models (Git LFS), predictions, warnings, SHAP, anomaly and comparison CSVs
archive/    older test and validation scripts (not needed to run the project)
docs/       presentation and project documents
```

## Setup

```bash
git clone https://github.com/mittalpatel1-cell/ExtremeEventWarning1.git
cd ExtremeEventWarning1
pip install -r requirements.txt
git lfs pull        # trained .pkl models are stored with Git LFS
```

## Run the dashboard

```bash
streamlit run src/dashboard.py
```

The dashboard reads `results/extreme_event_warnings.csv`, `results/model_comparison.csv` and `data/processed/event_labeled_dataset.csv`. It displays precomputed historical predictions, not a live forecast feed.

## Re-run the full pipeline (optional)

Run from the project root, in this order:

| # | Script | Purpose |
|---|---|---|
| 1 | `src/download_all_locations.py` | Download NASA POWER data for all 12 cities |
| 2 | `src/download_imd.py` | Extract IMD max temperature for the 12 locations |
| 3 | `src/download_noaa_oni.py` | Download NOAA ONI |
| 4 | `src/combine_data.py` | Merge NASA POWER and ONI |
| 5 | `src/combine_final_data.py` | Add IMD temperature |
| 6 | `src/prepare_ml_data.py` | Fill missing values, add calendar fields |
| 7 | `src/create_event_labels.py` | Percentile labels, rolling features, 7-day-ahead targets |
| 8 | `src/compare_models.py` | Random Forest vs Decision Tree vs SVM |
| 9 | `src/train_models.py` | Train and save Random Forest models, SHAP importance |
| 10 | `src/validate_compound_threshold.py` | Threshold check on 2015-2019 validation years |
| 11 | `src/train_improved_compound_model.py` | Train the recall-oriented compound model |
| 12 | `src/compare_compound_models.py` | Compare default and improved compound models |
| 13 | `src/anomaly_detection.py`, `src/30day_anomaly_detection.py` | Daily and 30-day anomaly scores |
| 14 | `src/predict_events.py` | Generate `results/extreme_event_warnings.csv` |

## Limitations

- Labels are project-defined. Percentile thresholds use the full 1997-2023 record, including the test years, and the dry-day label is a single-day proxy for drought.
- The test period covers four years and 457 compound days.
- Probabilities are not calibrated, and predictions for dates before 2020 are in-sample.
- The anomaly score is dominated by rainfall and does not by itself identify hot-dry states.
- The system has not been assessed by climate experts or users.

## Documentation

Final report, research paper, poster and presentation are in [`docs/`](docs/).

## Data sources

- [NASA POWER](https://power.larc.nasa.gov/)
- [India Meteorological Department](https://dsp.imdpune.gov.in/)
- [NOAA Oceanic Nino Index](https://www.cpc.ncep.noaa.gov/products/analysis_monitoring/ensostuff/ONI_v5.php)
