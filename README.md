# Vehicle Fuel Consumption Analysis

A student-style Python for Data Science project using the uploaded vehicle fuel consumption dataset.

## Dataset used
- Cleaned file: `data/vehicle_fuel_consumption.csv`\n- Original uploaded file copy: `data/vehicle_fuel_consumption_original.csv`
- Original records: 639
- Columns: year, make, model, vehicle_class, engine_size, cylinders, transmission, fuel, fuel_consumption, co2_emissions
- Year coverage: 2000 only
- Duplicate rows removed in analysis: 1
- Missing values in the uploaded source: none

## Project work
1. Data loading and inspection
2. Duplicate checking and cleaning
3. Exploratory analysis and group-by summaries
4. Six visualizations plus correlation analysis
5. K-Means clustering with Elbow and Silhouette methods
6. Classification: Logistic Regression and Decision Tree to predict fuel category
7. Linear Regression to predict fuel consumption
8. Evaluation using accuracy, precision/recall/F1, MAE, RMSE and R²

## Important note about the assignment
The original Infosys assignment asks for EPA Green Vehicle Guide data from 2008–2018 and specifically requests SmartWay classification and City MPG regression. The uploaded file is a different vehicle fuel consumption dataset with 2000-only records. It has no SmartWay, City MPG or Greenhouse Gas Score columns. This project therefore uses fuel-category classification and fuel-consumption regression as related alternatives. **Do not submit this as an exact match to the original assignment unless your instructor approves the dataset substitution.**

## Run locally
```bash
pip install -r requirements.txt
jupyter notebook
```
Open `notebooks/Vehicle_Fuel_Consumption_Analysis.ipynb` and run all cells.

## Dataset provenance
The CSV was supplied by the project owner in this conversation as `FuelConsumption (1).csv` inside `archive.zip`. If this came from Kaggle, add the original Kaggle dataset URL and author here before publishing. Do not claim a Kaggle source without verifying it.

## Repository structure
```text
Vehicle-Fuel-Consumption-Analysis/
├── data/
│   └── vehicle_fuel_consumption.csv
├── notebooks/
│   └── Vehicle_Fuel_Consumption_Analysis.ipynb
├── outputs/
│   ├── data_summary.json
│   └── plots/
├── models/
├── README.md
├── requirements.txt
└── .gitignore
```
