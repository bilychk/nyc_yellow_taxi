# NYC Yellow Taxi — Demand Forecasting.
 
Predicting ride demand by pickup zone and hour of day using NYC's public Yellow Taxi trip data.
 
## Problem
 
Ride demand is not uniform across space or time — some zones and hours are consistently busier than others. This project builds a model that estimates the expected number of ride pickups per zone and hour, based on historical trip data.
 
## Data
 
- Source: [NYC TLC Trip Record Data](https://www.nyc.gov/site/tlc/about/tlc-trip-record-data.page) (public, official dataset)
- Each row is one taxi trip, including pickup/dropoff datetime and location (zone or coordinates).
- Data is not included in this repository (see `.gitignore`) — download instructions will be added in the notebook.
## Project structure
 
```
nyc_yellow_taxi/
├── data/            # raw and processed data (not tracked in git)
├── notebooks/       # exploratory analysis and modeling notebooks
├── requirements.txt # Python dependencies
└── README.md
```
 
## Approach
 
1. Exploratory data analysis — demand patterns by hour, day of week, and zone.
2. Feature engineering — temporal features, lag features, spatial bucketing.
3. Baseline model — historical averages per (zone, hour).
4. Machine learning model — gradient boosting, compared against the baseline.
5. Time-based validation — train on past weeks, test on a future period.
6. Model interpretation — feature importance.

## Stack
 
- Python 3
- pandas, numpy
- matplotlib, seaborn
- scikit-learn, LightGBM/XGBoost
- H3 (geospatial indexing)