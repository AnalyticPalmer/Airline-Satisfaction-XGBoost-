# ✈️ Airline Customer Satisfaction Prediction using XGBoost

## Project – Discovery-to-Action (DTA) Framework

## Project Overview

Customer satisfaction is a critical driver of customer loyalty, brand reputation, and long-term profitability in the airline industry. This project develops an end-to-end machine learning solution capable of predicting passenger satisfaction while identifying the operational factors that most strongly influence customer experience.

Following the Discovery-to-Action (DTA) framework, the project progresses from data preparation and exploratory analysis to predictive modeling and business recommendations.

Three machine learning models were developed and evaluated:

* Decision Tree
* Random Forest
* Optimized XGBoost

The final recommendation is based on comparative evaluation using Accuracy, Precision, Recall, F1-Score, and ROC-AUC.

---

# Business Problem

Airlines collect thousands of customer satisfaction surveys every day.

Manually identifying dissatisfied passengers is difficult and often reactive.

The objective of this project is to build a predictive model capable of identifying customer satisfaction early enough for airlines to take proactive action.

---

# Project Objectives

* Build an end-to-end machine learning pipeline.
* Predict airline customer satisfaction.
* Optimize an XGBoost classifier using GridSearchCV.
* Compare multiple machine learning algorithms.
* Identify the operational drivers of customer satisfaction.
* Translate technical findings into business recommendations.
* Produce a deployment-ready machine learning solution.

---

# Dataset

This project uses a synthetic airline customer satisfaction dataset containing approximately **50,000 passenger records**.

The dataset includes passenger demographics, travel information, service quality ratings, operational metrics, and customer satisfaction labels.

### Features

* Passenger_ID
* Gender
* Age
* Customer_Type
* Travel_Type
* Class
* Flight_Distance
* Departure_Delay
* Arrival_Delay
* Seat_Comfort
* Food_Quality
* Inflight_Service
* WiFi_Service
* Entertainment
* Online_Boarding
* Checkin_Service
* Baggage_Handling
* Leg_Room
* Cleanliness
* Value_for_Money
* Satisfaction (Target)

---

# Machine Learning Workflow

## Discovery Phase

* Data loading
* Data exploration
* Data cleaning
* Exploratory Data Analysis (EDA)
* Statistical summaries
* Visualization

## Technical Phase

* Data preprocessing
* Label encoding
* Train-test split
* Decision Tree classifier
* Random Forest classifier
* XGBoost classifier
* Hyperparameter tuning using GridSearchCV
* Model evaluation
* Feature importance analysis
* Model comparison

## Action Phase

* Executive summary
* Strategic recommendations
* Deployment considerations
* Ethical considerations
* Project limitations
* Future enhancements

---

# Technologies Used

* Python
* Pandas
* NumPy
* Matplotlib
* Seaborn
* Scikit-learn
* XGBoost
* Joblib
* Jupyter Notebook

---

# Model Performance

The three supervised learning models were evaluated using the same testing dataset.

Evaluation metrics include:

* Accuracy
* Precision
* Recall
* F1-Score
* ROC-AUC

The Optimized XGBoost classifier achieved the best overall performance and is recommended for deployment due to its superior predictive accuracy and ability to generalize to unseen data.

---

# Key Business Insights

Feature importance analysis identified the following operational factors as the strongest drivers of customer satisfaction:

* Seat Comfort
* Inflight Service
* Cabin Cleanliness
* Online Boarding
* Departure Delay
* Arrival Delay
* WiFi Quality
* Food Quality
* Leg Room
* Check-in Service

These insights enable airline leadership to prioritize investments where they are likely to produce the greatest improvement in customer satisfaction.

---

# Project Structure

```
Airline-Satisfaction-XGBoost-Capstone/
│
├── data/
├── models/
├── notebooks/
├── images/
├── README.md
├── requirements.txt
└── .gitignore
```

---

# Installation

Clone the repository:

```bash
git clone https://github.com/your-username/Airline-Satisfaction-XGBoost-Capstone.git
```

Move into the project folder:

```bash
cd Airline-Satisfaction-XGBoost-Capstone
```

Install dependencies:

```bash
pip install -r requirements.txt
```

Launch Jupyter Notebook:

```bash
jupyter notebook
```

Open:

```
capstone_xgboost_airline.ipynb
```

---

# Future Improvements

* SHAP explainability
* Streamlit deployment
* REST API using FastAPI
* Cloud deployment (AWS, Azure, GCP)
* Automated model retraining
* Model monitoring and drift detection

---

# Author

**Ogiriki Palmer**

AI & Machine Learning Engineer

---

# License

This project is intended for educational and portfolio purposes.
