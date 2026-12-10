# RedSeaCast

**Context-Aware AI-Based Vessel Arrival-Time Prediction at Jeddah Islamic Port**

Senior Project (Phase 1), Artificial Intelligence Department, College of Computer Science and Engineering, University of Jeddah, 2026–2027.
Supervisor: Dr. Najlaa Alshatri.

## About the project

RedSeaCast predicts the remaining time to arrival (RTA), in hours, of container vessels approaching Jeddah Islamic Port. In this project, arrival means the vessel entering a 20-km zone around the port, not berthing.

**Research question:** Do weather and sea conditions and Hijri calendar periods improve the prediction of a container vessel's remaining time to arrival at Jeddah Islamic Port, beyond AIS movement and vessel characteristics?

## Data

The dataset contains 4,017 samples from 114 voyages of 83 container vessels.

| Source | Data |
|---|---|
| DataDocked | AIS positions, speed and course; vessel particulars (length, TEU, year built) |
| Saudi Ports Authority (Mawani) | Port-call records, used to select vessels and check voyage matching |
| Open-Meteo (ERA5 and marine model) | Wind, waves, swell, air temperature, pressure, precipitation |
| hijridate (Umm al-Qura calendar) | Hijri month and day; Ramadan, Eid al-Fitr, Dhu al-Qadah and Dhu al-Hijjah indicators |

## Method

- **Models:** Random Forest (main model), XGBoost and LSTM.
- **Experiments:**
  1. AIS and vessel features
  2. Experiment 1 + weather and sea conditions
  3. Experiment 2 + Hijri calendar features
- **Baselines:** training mean, training median, current-SOG and closing-speed estimates.
- **Evaluation:** vessels split into development (80%) and test (20%) sets, so test vessels are never seen in training. Nested five-fold vessel-grouped cross-validation is used on the development set. Metrics are MAE, voyage-level MAE, RMSE and R².
- **Explainability:** SHAP.

## Main results

- On the test set (21 voyages of 17 vessels), the three models reached an MAE of 8.60–8.80 hours, about 30% lower than the training median baseline.
- Weather and Hijri calendar features did not improve Random Forest or XGBoost, but slightly improved the LSTM.
- Distance to the port and speed-based travel-time estimates were the most important features.
- The largest errors occurred near the port, where waiting times are not measured in the available data.

## Files

| File | Description |
|---|---|
| `project_Final.ipynb` | Full pipeline: data preparation, feature engineering, model training, evaluation and SHAP analysis |

## How to run

1. Open `project_Final.ipynb` in Jupyter Notebook or Google Colab.
2. Place the dataset file `samples.csv` in the same folder.
3. Run the cells in order.

## Data availability

The dataset is not included in this repository. The AIS data and vessel particulars were purchased from DataDocked under a paid subscription, and the Mawani port-call records were provided privately for this study, so the data cannot be shared publicly. The notebook keeps all outputs, so the results can be reviewed without running the code.

## Team

| Name | Student ID |
|---|---|
| Hala Alali | 2311186 |
| Razan Alzahrani | 2311199 |
| Weam Bahazig | 2310696 |
| Nouran Alharbi | 2110024 |
| Farah Almutawa | 2317493 |
