State-Level Carbon Emissions Prediction in India

Predicting Indian state-level per capita $\text{CO}_2$ emissions (kg per person) using machine learning regression models (Linear Regression, Random Forest Regressor, and Bayesian Ridge) and comparing model accuracy across error and goodness-of-fit metrics.

1. Problem Statement

Accurate estimation of regional carbon emissions is essential for planning renewable energy transitions, evaluating energy-efficiency policies, and lowering environmental footprints. This project models state-wise per capita $\text{CO}_2$ emissions across India using accompanying air pollutant indicators ($\text{CO}$ and $\text{CH}_4$), temporal progression (Year), and grid renewable energy penetration (Grid Renewable Share (%)), comparing linear and ensemble tree-based regression algorithms.

2. Dataset Overview
Baseline File: cleaned_CarbonEmissionIndia.csv (28 Indian states with per capita $\text{CO}_2$, $\text{CO}$, and $\text{CH}_4$ in kg per person)
Expanded Modeling File: augmented_CarbonEmissionIndia-v2.csv (140 records covering 28 Indian states across 2021–2025, preserving the exact baseline values for 2023 and incorporating Grid Renewable Share (%))

Note: The expanded file is augmented data. Values added beyond the 2023 baseline should not be read as official measurements.

Column Name	Role	Description
States	Identifier	Name of the Indian state (28 states)
Year	Feature (X)	Observation year (2021 to 2025)
per capita CO (kg per person)	Feature (X)	Annual per capita Carbon Monoxide emissions
per capita CH4 (kg per person)	Feature (X)	Annual per capita Methane emissions
Grid Renewable Share (%)	Feature (X)	Percentage share of renewable energy in the state power grid
per capita CO2 (kg per person)	Target (y)	Annual per capita Carbon Dioxide emissions
3. Repository Structure
text
carbon-emissions-prediction/
├── data/
│   ├── cleaned_CarbonEmissionIndia.csv
│   └── augmented_CarbonEmissionIndia-v2.csv
├── src/
│   └── train_and_compare.py
├── outputs/
│   ├── multi_model_comparison_dashboard.png
│   └── clear_model_comparison.png
└── README.md
4. Methodology
Split: random 75% train / 25% test (random_state=42)
Linear Regression and Bayesian Ridge: features scaled with StandardScaler
Random Forest: 200 trees (random_state=42), no scaling
Metrics: MAE, MSE, RMSE and $R^2$
5. Results
Model	MAE	MSE	RMSE	$R^2$
Linear Regression	365.05	229,611.72	479.18	0.3063
Bayesian Ridge	362.39	228,254.45	477.76	0.3104
Random Forest	174.21	79,672.42	282.26	0.7593
6. How to Run
bash
pip install pandas numpy scipy scikit-learn matplotlib
python src/train_and_compare.py
7. Limitations and Future Work
The same states appear in both training and testing, so these scores do not show performance on unseen states. A separate 5-fold check grouped by state gave Random Forest an $R^2$ of about -0.45.
The data covers only 28 states and includes augmented records.
Energy use, industry and transport features are not included.
Next steps: use measured multi-year data, validate by state and year, add features and tune the models.
