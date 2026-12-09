# EV Adoption & Charging Demand Prediction

A Machine Learning-based application that forecasts Electric Vehicle (EV) adoption trends across counties and provides insights to support future EV charging infrastructure planning.

The project uses historical EV population data, a trained Random Forest Regression model, and an interactive Streamlit dashboard to generate 36-month forecasts and compare adoption trends across multiple counties.

## Project Overview

The increasing adoption of Electric Vehicles creates a growing need for reliable charging infrastructure and effective planning.

This project analyzes historical EV registration data and predicts future EV adoption trends at the county level. These forecasts can help understand potential growth in EV usage and support decisions related to future charging infrastructure requirements.

## Objectives

- Analyze historical Electric Vehicle population data.
- Predict future EV adoption trends using Machine Learning.
- Generate forecasts for the next 36 months.
- Compare EV adoption trends across multiple counties.
- Visualize historical and predicted EV growth.
- Provide an interactive dashboard for exploring forecast results.

## Key Features

- **EV Adoption Forecasting:** Predicts EV population trends for the next three years.
- **County Selection:** Allows users to select a county and view its forecast.
- **Multi-County Comparison:** Compares adoption trends across up to three counties.
- **Growth Analysis:** Displays percentage growth between historical and forecasted cumulative EV totals.
- **Interactive Dashboard:** Presents forecast results and visualizations using Streamlit.
- **Historical vs Forecast Comparison:** Displays historical and predicted adoption trends together.

## Technology Stack

| Technology | Purpose |
|---|---|
| Python | Application development |
| Pandas | Data manipulation and preprocessing |
| NumPy | Numerical operations and feature calculations |
| Scikit-learn | Machine Learning |
| Random Forest Regressor | EV adoption prediction |
| Streamlit | Interactive web application |
| Matplotlib | Data visualization |
| Joblib | Loading the trained ML model |
| Jupyter Notebook | Data analysis and model development |

## Dataset

The project uses Electric Vehicle Population by County data.

**Dataset:** `Electric_Vehicle_Population_By_County.csv`

The dataset contains county-level EV population information used to analyze historical adoption patterns and prepare data for model training.

Preprocessed data is stored in `preprocessed_ev_data.csv` and used by the Streamlit application.

## Project Workflow

1. **Data Collection:** Load historical EV population data.
2. **Data Preprocessing:** Clean and prepare the dataset for analysis.
3. **Feature Engineering:** Generate time-based, lag, rolling-average and growth-related features.
4. **Model Development:** Train a Random Forest Regression model to predict EV adoption.
5. **Model Saving:** Save the trained model using Joblib.
6. **Forecasting:** Generate predictions for the next 36 months.
7. **Visualization:** Display historical and predicted EV adoption trends.
8. **County Comparison:** Compare forecasts and growth across selected counties.
9. **Dashboard Development:** Present results through an interactive Streamlit application.

## Machine Learning Approach

**Random Forest Regression**

Random Forest Regression is used to estimate future EV adoption based on historical patterns and engineered features.

The forecasting application uses features including:

- County encoding
- Months since the beginning of the dataset
- Previous EV population values (lag features)
- Three-month rolling average
- Percentage changes in recent EV population
- EV growth trend

The trained model is saved as `forecasting_ev_model.pkl` and loaded by the Streamlit application.

## Application

The Streamlit application provides:

- County selection through a dropdown.
- 36-month EV adoption forecasting.
- Historical and forecasted cumulative EV trend visualization.
- Percentage growth summary.
- Comparison of up to three counties.

## Repository Structure

```text
EV-Charging-Demand-Prediction-project/
│
├── EV_Adoption_Forecasting.ipynb
├── Electric_Vehicle_Population_By_County.csv
├── Electric_Vehicle_Population_By_County (1).csv
├── preprocessed_ev_data.csv
├── forecasting_ev_model.pkl
├── app.py
├── ev-car-factory.jpg
├── requirements.txt
└── README.md
```

## Installation and Execution

### 1. Clone the repository

```bash
git clone https://github.com/Vedareddy2324/EV-Charging-Demand-Prediction-project.git
```

### 2. Navigate to the project directory

```bash
cd EV-Charging-Demand-Prediction-project
```

### 3. Install dependencies

```bash
pip install -r requirements.txt
```

### 4. Run the Streamlit application

```bash
streamlit run app.py
```

The application will open in your browser.

## Expected Outcome

The application generates county-level EV adoption forecasts for the next 36 months and provides visual comparisons of historical and predicted cumulative EV population.

These insights can support preliminary planning for future EV charging infrastructure and resource requirements.

**Note:** EV adoption forecasts are used as an indicator for potential charging infrastructure needs. This application does not directly calculate electricity consumption or charging-station utilization.

## Future Enhancements

- Integrate real-time EV registration data.
- Include charging station availability and utilization data.
- Forecast actual charging demand in kWh.
- Explore additional Machine Learning and time-series forecasting models.
- Extend analysis to more geographical regions.
- Deploy the application on a cloud platform.

## Author

**Veda Reddy**

Computer Science and Engineering Graduate

- GitHub: [Vedareddy2324](https://github.com/Vedareddy2324)
- LinkedIn: [Veda Reddy](https://www.linkedin.com/in/veda-reddy-4589052b0/)
