** Smart Energy Optimization using Machine Learning**

This project demonstrates a machine learning–based energy management system that predicts energy consumption and optimizes operational parameters to reduce power usage. It combines Random Forest regression with numerical optimization to find energy-efficient settings under real-world constraints.

**Key Features**

Synthetic energy consumption dataset generation

Energy usage prediction using Random Forest Regressor

Model evaluation using Mean Squared Error (MSE)

Constrained optimization using SciPy

Simulation of real-world energy scenarios

Optimization of temperature, occupancy, and base load

** How It Works**
1. Data Generation

A synthetic dataset is created using:

Hour of day

Ambient temperature

Occupancy percentage

Base electrical load

Energy consumption is calculated using a weighted formula with added noise.

2. Machine Learning Model

Algorithm: Random Forest Regressor

Inputs: hour, temp, occupancy, base_load

Output: energy consumption (kW)

3. Optimization Strategy

Using SciPy’s minimize function, the model:

Predicts energy consumption

Searches for optimal values of:

Temperature (18–26°C)

Occupancy (0–100%)

Base load (10–50 kW)

Minimizes predicted energy usage under constraints

** Technologies Used**

Python

Pandas

NumPy

Scikit-learn

SciPy

** Installation**

Install dependencies using:

pip install pandas numpy scikit-learn scipy

** Usage**

Run the script:

python energy_optimizer.py


Example output:

Model MSE: 4.85

Scenario: Hour 14, Temp 32C, Occ 80%
Original Estimated Consumption: 102.34 kW
Optimized Settings: Temp=22.0C, Occ=50.0, Base=25.0
Optimized Consumption: 85.12 kW

** Project Structure**
├── energy_optimizer.py
├── README.md
└── requirements.txt

** Applications**

Smart buildings

Energy-efficient HVAC systems

Industrial power management

Smart grids and IoT systems

Sustainability & green energy research

**Future Enhancements**

Use real-world energy datasets

Add time-series forecasting

Integrate reinforcement learning

Build a dashboard using Streamlit

Deploy as an API

** Author**
Thrisha SM
