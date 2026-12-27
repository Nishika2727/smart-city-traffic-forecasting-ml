# 🚦 Smart City Traffic Pattern Forecasting using Machine Learning

## 📌 Project Overview
Traffic congestion is a major challenge in cities. This project forecasts the number of vehicles at four city junctions using historical traffic data, to help authorities manage traffic, adjust signal timings and plan infrastructure.

## 🎯 Problem Statement
Traffic changes across hours, weekdays, weekends and seasons. The goal is to predict future vehicle counts so that authorities can prepare for congestion.

## 📂 Dataset
| File | Columns |
|------|---------|
| Training | DateTime, Junction, Vehicles (target), ID |
| Test | DateTime, Junction, ID |

## 🛠 Technologies Used
Python, Pandas, NumPy, Matplotlib, Scikit-learn, Jupyter Notebook

## 📊 Workflow
1. Load and understand the data
2. Preprocess and explore it
3. Create date and time features
4. Split by time (older data to train, recent data to validate)
5. Compare a baseline with the model
6. Predict on the test data and export results

## 🔍 Feature Engineering
From `DateTime`: Year, Month, Day, Hour and Day of Week. `Junction` is also used. `ID` is left out.

## 🤖 Models
- **Baseline:** average traffic for the same junction, weekday and hour
- **Main model:** Random Forest Regressor

## 📈 Results
Validated on the most recent part of the data.

| Model | MAE | RMSE | R² |
|-------|-----|------|----|
| Baseline| 11.97   | 17.44    | 0.59    |            
| Random Forest |  5.38  | 9.37   |0.88|

## 📁 Project Structure
```
smart-city-traffic-forecasting-ml/
├── Smart_City_Traffic_Forecasting.ipynb
├── train_aWnotuB.csv
├── datasets_8494_11879_test_BdBKkAj.csv
├── predictions.csv
├── README.md
└── requirements.txt
```

## 🚀 How to Run
```bash
git clone https://github.com/Sushmitha-A-M/smart-city-traffic-forecasting-ml.git
cd smart-city-traffic-forecasting-ml
pip install -r requirements.txt
jupyter notebook
```
Open the notebook and run all cells.

## 🌍 Applications
Signal optimization, congestion prediction, infrastructure planning, emergency routing and public transport planning.

## ⚠️ Limitations
Weather, holidays, accidents and road works are not included, so unusual traffic may be predicted poorly.

## 📚 Future Improvements
- Add weekend and holiday features
- Compare XGBoost, ARIMA and Prophet
- Build and deploy a Streamlit dashboard

## 👩‍💻 Author
**Nishika**
B.Tech Artificial Intelligence and Data Science
