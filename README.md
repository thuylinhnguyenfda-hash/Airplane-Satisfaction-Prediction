# Airline Passenger Satisfaction Prediction 

**Course:** Data Analysis with Python

**Institution:** National Economics University (NEU) - Faculty of Data Science and Artificial Intelligence

**Instructor:** Tran Hung

**Term:** May 2026

## Project Overview

This project aims to analyze and predict airline passenger satisfaction using data analysis and machine learning techniques. By examining various flight factors, services, and passenger demographics, we identify the key drivers of customer satisfaction and provide actionable business insights for airline operators to improve their service quality.

## Dataset

The dataset used for this project is publicly available on Kaggle:
**[Airline Passenger Satisfaction Dataset](https://www.kaggle.com/datasets/teejmahal20/airline-passenger-satisfaction)**

It contains data on passenger demographics, flight details, and ratings across various pre-flight and in-flight services. The target variable is the overall passenger satisfaction (*Satisfied* vs. *Neutral/Dissatisfied*).

## Team Members & Task Assignment (Group 04)

*Note: The workload was distributed equally. Each member was responsible for both the **Python coding implementation** and writing the corresponding section in the **final PDF report** for their assigned phase.*

| Student ID | Full Name | Assigned Phase (Code & Report) |
| --- | --- | --- |
| 11247130 | Nguyen Hong Anh | Data Cleaning, Pipeline Design & Github Lead |
| 11247141 | Vu Thi Phuong Anh | Feature Engineering & Data Preprocessing |
| 11247186 | Nguyen Phuong Linh | Model Building & Training |
| **11247188** | **Nguyen Thi Thuy Linh** | **Exploratory Data Analysis (EDA) & Data Visualization** |
| 11247212 | Hoang Thanh Nhan | Model Evaluation & Conclusion |


## Key Insights & Business Recommendations

Through our Exploratory Data Analysis and model interpretation, we derived the following core insights:

1. **Cabin Class Gap:** Business class service remains the primary differentiator in passenger satisfaction.
2. **Digital Priority:** Online boarding and Inflight Wi-Fi are the most impactful service levers.
3. **Expectation Management:** Personal travelers in Economy are the most at-risk group due to high cost-sensitivity and lower service scores.
4. **Operational Focus:** Punctuality (delays) is a baseline expectation but not a competitive differentiator compared to service quality.
5. **Loyalty isn't enough:** Service consistency is necessary even for loyal customers to maintain satisfaction.

## Modeling & Results

Multiple machine learning models were tested to classify passenger satisfaction.

* **Best Model:** **XGBoost** * **Performance:** Achieved **~96% accuracy** with minimal overfitting.
* **Conclusion:** The model is highly robust, making it ideal for production deployment to predict future passenger satisfaction based on service metrics.

## Repository Structure

* `Airline_satisfaction_project.ipynb`: The main Jupyter Notebook containing the end-to-end Python pipeline (Data Cleaning, EDA, Modeling, Evaluation).
* `Group_04_DS66A_Airplane_Satisfaction_prediction.pdf`: The comprehensive final project report detailing our methodology, statistical inferences, and business conclusions.

## Tools & Libraries Used

* **Language:** Python 3
* **Libraries:** Pandas, NumPy, Matplotlib, Seaborn, Scikit-learn, XGBoost
