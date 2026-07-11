# 🚦 Smart City Traffic Pattern Forecasting using Machine Learning

## 📌 Project Overview

Smart cities aim to improve urban living by using technology to optimize public services. One of the major challenges in urban environments is traffic congestion. This project focuses on forecasting traffic patterns at four city junctions using historical traffic data.

The objective is to build a machine learning model that predicts the number of vehicles at different junctions based on date and time features. These predictions can help government authorities improve traffic management, optimize signal timings, and plan future infrastructure development.

---

## 🎯 Problem Statement

The government is transforming cities into smart cities and wants to develop a robust traffic management system. Traffic varies across weekdays, weekends, holidays, and different seasons. Predicting future traffic helps authorities prepare for congestion and make informed decisions for infrastructure planning.

---

## 📂 Dataset

The project uses two datasets:

- **Training Dataset**
  - DateTime
  - Junction
  - Vehicles (Target Variable)
  - ID

- **Test Dataset**
  - DateTime
  - Junction
  - ID

The goal is to predict the **Vehicles** column for the test dataset.

---

## 🛠 Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Scikit-learn
- Jupyter Notebook

---

## 📊 Machine Learning Workflow

1. Data Loading
2. Data Understanding
3. Data Preprocessing
4. Feature Engineering
5. Exploratory Data Analysis (EDA)
6. Train-Test Split
7. Model Building
8. Model Evaluation
9. Traffic Prediction
10. Result Export

---

## 🔍 Feature Engineering

The following features were extracted from the DateTime column:

- Year
- Month
- Day
- Hour
- Day of Week

These engineered features improve the model's ability to learn traffic patterns.

---

## 🤖 Machine Learning Model

**Random Forest Regressor**

The model was trained to predict vehicle count using historical traffic data.

---

## 📈 Evaluation Metrics

The model performance was evaluated using:

- Mean Absolute Error (MAE)
- Mean Squared Error (MSE)
- Root Mean Squared Error (RMSE)
- R² Score

---

## 📁 Project Structure

```
Smart_City_Traffic_Forecasting/
│
├── Smart_City_Traffic_Forecasting.ipynb
├── train_aWnotuB.csv
├── test_BdBKkAj.csv
├── predictions.csv
├── README.md
└── requirements.txt
```

---

## 🚀 How to Run

1. Clone this repository

```bash
git clone https://github.com/yourusername/Smart_City_Traffic_Forecasting.git
```

2. Install the required libraries

```bash
pip install -r requirements.txt
```

3. Open the Jupyter Notebook

```bash
jupyter notebook
```

4. Run all cells to train the model and generate predictions.

---

## 📊 Results

- Successfully analyzed historical traffic patterns.
- Performed feature engineering from date and time.
- Built a Random Forest Regression model.
- Predicted traffic volume for unseen test data.
- Generated predictions for smart city traffic forecasting.

---

## 🌍 Real-World Applications

- Smart Traffic Signal Optimization
- Congestion Prediction
- Infrastructure Planning
- Emergency Route Management
- Public Transport Planning
- Smart City Development

---

## 📚 Future Improvements

- Compare multiple regression models.
- Implement ARIMA and Prophet for time-series forecasting.
- Use XGBoost for improved prediction accuracy.
- Build an interactive dashboard using Streamlit.
- Deploy the model as a web application.

---

## 👩‍💻 Author

**Nishika**

B.Tech Artificial Intelligence and Data Science

Passionate about Machine Learning, Data Science, Artificial Intelligence, and Smart City Technologies.

---

⭐ If you found this project useful, consider giving this repository a star!
