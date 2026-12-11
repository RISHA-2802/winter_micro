# State-Level Carbon Emissions Prediction in India

Predicting Indian state-level per capita $\text{CO}_2$ emissions (`kg per person`) using machine learning regression models (**Linear Regression**, **Random Forest Regressor**, and **Bayesian Ridge**) and comparing model accuracy across error and goodness-of-fit metrics.

---

## 1. Problem Statement

Accurate estimation of regional carbon emissions is essential for planning renewable energy transitions, evaluating energy-efficiency policies, and lowering environmental footprints. This project models state-wise per capita $\text{CO}_2$ emissions across India using accompanying air pollutant indicators ($\text{CO}$ and $\text{CH}_4$), temporal progression (`Year`), and grid renewable energy penetration (`Grid Renewable Share (%)`), comparing linear and ensemble tree-based regression algorithms.

---

## 2. Dataset Overview

* **Baseline File:** `cleaned_CarbonEmissionIndia.csv` (28 Indian states with per capita $\text{CO}_2$, $\text{CO}$, and $\text{CH}_4$ in `kg per person`)
* **Expanded Modeling File:** `augmented_CarbonEmissionIndia-v2.csv` (140 records covering 28 Indian states across `2021–2025`, preserving the exact baseline values for `2023` and incorporating `Grid Renewable Share (%)`)

| Column Name | Role | Description |
| :--- | :--- | :--- |
| `States` | Identifier | Name of the Indian state (28 states) |
| `Year` | Feature (`X`) | Observation year (`2021` to `2025`) |
| `per capita CO (kg per person)` | Feature (`X`) | Annual per capita Carbon Monoxide emissions |
| `per capita CH4 (kg per person)` | Feature (`X`) | Annual per capita Methane emissions |
| `Grid Renewable Share (%)` | Feature (`X`) | Percentage share of renewable energy in the state power grid |
| `per capita CO2 (kg per person)` | Target (`y`) | Annual per capita Carbon Dioxide emissions |

---

## 3. Repository Structure

```text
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
