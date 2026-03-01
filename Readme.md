# 🌱 Eco-AI: Static Energy & Carbon Footprint Estimator

## 📌 Project Mission

This project proposes an AI-based system to estimate the energy consumption and carbon footprint of software programs **without executing them**.

The system:
1. Performs static structural analysis of source code.
2. Extracts computational features.
3. Uses a trained regression model to predict energy usage.
4. Converts predicted energy into CO₂ emissions.
5. Promotes sustainable and environmentally responsible software development.

---

# 🧠 System Architecture

Source Code  
    ↓  
AST Feature Extraction  
    ↓  
Structural Complexity Engine  
    ↓  
Machine Learning Regression Model  
    ↓  
Hardware Adjustment Layer  
    ↓  
Energy Prediction (kWh)  
    ↓  
Carbon Conversion  
    ↓  
CO₂ Emission Output  

---

# 🏗 Repository Structure

eco-ai-energy-estimator/
│
├── README.md
│
├── data/
│   ├── raw/
│   ├── processed/
│   └── dataset.csv
│
├── feature_extractor/
│   └── code_parser.py
│
├── complexity_engine/
│   └── complexity_model.py
│
├── hardware/
│   └── hardware_adjustment.py
│
├── model/
│   ├── train.py
│   ├── predict.py
│   └── energy_model.pkl
│
├── carbon/
│   └── carbon_calculator.py
│
├── api/
│   └── app.py
│
└── requirements.txt

---

# 🤖 AI Model Design

We implement a hybrid analytical + machine learning model.

## Stage 1 – Structural Complexity Model

C_s = αL + βLo + γF + δCl + εD + ζCond + ηOp

Where:
L = lines of code  
Lo = number of loops  
F = number of functions  
Cl = number of classes  
D = nesting depth  
Cond = number of conditionals  
Op = estimated operations  

---

## Stage 2 – Data-Driven Energy Prediction

E_base = f(C_s)

Where f is a trained regression model.

---

## Stage 3 – Hardware Adjustment

E_final = E_base × H_f

H_f = 1 + (CPU_usage / 100) - (available_ram / total_ram)

---

## Stage 4 – Carbon Conversion

CO₂ = E_final × CI

Where CI = Carbon Intensity (kg CO₂ per kWh)

---

# 📊 Evaluation Metrics

- Mean Absolute Error (MAE)
- Root Mean Squared Error (RMSE)
- R² Score
- Feature Importance Analysis

---

# 👥 Team Responsibilities & ChatGPT Prompts

Each member must copy their prompt below and paste into ChatGPT to receive implementation guidance.

---

# 👨‍💻 1. AI / ML Lead

## Responsibility
- Train regression models
- Compare Linear vs Random Forest
- Evaluate MAE, RMSE, R²
- Save best model
- Perform feature importance analysis

## ChatGPT Prompt

```
I am building an AI-based static energy estimation system.

My dataset contains:
- lines_of_code
- num_loops
- num_functions
- num_classes
- nesting_depth
- num_conditionals
- estimated_operations
- energy_kwh

Guide me step-by-step to:
1. Split dataset properly
2. Train Linear Regression
3. Train Random Forest Regressor
4. Compare MAE, RMSE, R²
5. Plot feature importance
6. Save best model using joblib

Write clean production-ready Python code.
Explain bias-variance tradeoff in this context.
```

---

# 📊 2. Data Analyst

## Responsibility
- Collect 300–1000 Python programs
- Measure energy usage using CodeCarbon or pyRAPL
- Create dataset.csv
- Perform EDA
- Clean and normalize dataset

## ChatGPT Prompt

```
I am responsible for dataset creation for an AI-based energy prediction system.

Guide me step-by-step to:
1. Use CodeCarbon or pyRAPL to measure energy of Python programs
2. Store structural features + energy_kwh into CSV
3. Perform exploratory data analysis
4. Normalize dataset properly
5. Detect and remove outliers

Provide Python scripts and explanations.
```

---

# 🔍 3. Feature Extraction Developer

## Responsibility
- Build AST-based code parser
- Extract structural metrics
- Support multi-file parsing
- Return feature dictionary

## ChatGPT Prompt

```
I need to build a Python AST-based static code analyzer.

It must:
- Count lines_of_code
- Count num_loops
- Count num_functions
- Count num_classes
- Compute nesting_depth
- Count num_conditionals
- Estimate operations

Write clean modular Python code using ast module.
Also explain how NodeVisitor works.
```

---

# ⚙ 4. Hardware Modeling Developer

## Responsibility
- Capture CPU usage
- Capture available RAM
- Normalize hardware values
- Implement hardware adjustment formula

## ChatGPT Prompt

```
I need to implement hardware adjustment for an AI energy prediction system.

Tasks:
1. Use psutil to get CPU usage and available RAM
2. Normalize values properly
3. Implement hardware factor formula:
   H_f = 1 + (CPU_usage / 100) - (available_ram / total_ram)
4. Write reusable Python functions
5. Explain reasoning behind normalization

Provide production-ready code.
```

---

# 🌱 5. Carbon & Sustainability Analyst

## Responsibility
- Research carbon intensity values
- Implement energy to CO2 conversion
- Allow region-based carbon intensity

## ChatGPT Prompt

```
I need to convert predicted energy (kWh) into CO2 emissions.

Tasks:
1. Research average carbon intensity (kg CO2 per kWh)
2. Implement CO2 = Energy × CI
3. Allow region-based carbon intensity input
4. Write clean reusable Python module
5. Explain environmental significance

Provide formulas and code.
```

---

# 🌐 6. Web/API Developer

## Responsibility
- Build REST API
- Accept source code input
- Return energy and CO2 prediction
- Integrate trained model

## ChatGPT Prompt

```
I need to build a Flask or FastAPI backend for an AI energy estimator.

Requirements:
1. Accept code input via POST request
2. Call feature extractor
3. Load trained model
4. Predict energy
5. Apply hardware adjustment
6. Convert to CO2
7. Return JSON response

Write clean modular API code.
Explain endpoint design.
```

---

# 🚀 Future Enhancements

- Multi-language support
- Deep learning models
- IDE plugin integration
- CI/CD integration
- Real-time energy monitoring

---

# 🎯 Project Goal

To create a scalable AI-based sustainability tool that enables developers to understand the environmental impact of their code before execution.
