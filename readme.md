# Big Data Machine Learning – Arrest Prediction using PySpark

## Project Overview
This project applies scalable machine learning techniques on a large public crime dataset to predict whether a reported incident will result in an arrest.

The system demonstrates the complete big-data lifecycle:
- data ingestion  
- preprocessing  
- feature engineering  
- distributed model training  
- evaluation  
- hyperparameter tuning  
- scalability experiments  
- dashboard export for visualization  

PySpark MLlib is used to ensure models can run efficiently on large datasets.

---

## Objectives
The project aims to:
- Predict arrest outcomes from crime characteristics.
- Compare multiple machine learning algorithms.
- Evaluate performance using multiple metrics.
- Measure computational scalability.
- Provide business-ready outputs for Tableau dashboards.

---

## Machine Learning Task
This is a binary classification problem.

Target variable:
- label = 1 → Arrest made  
- label = 0 → No arrest

---

## Technologies Used
- PySpark  
- Spark MLlib  
- Pandas  
- NumPy  
- Matplotlib  
- Seaborn  
- Tableau  

---

## Dataset
The dataset includes crime incidents with attributes such as:
- primary crime type  
- location description  
- police district and beat  
- date and time  
- arrest status  

Only the most recent five years of data are used to reflect current patterns.

---

## System Workflow

### 1. Data Ingestion
- CSV data is loaded into a Spark DataFrame.
- Schema is inferred automatically.
- Operations are executed in distributed fashion.

### 2. Data Filtering
- Records limited to the last five years.
- Invalid or missing timestamps are removed.

### 3. Feature Engineering
New variables derived from time:
- hour of day  
- month  
- day of week  
- weekend indicator  
- night indicator  

Categorical variables are indexed for machine learning.

### 4. Data Cleaning
- Missing values replaced.
- Unknown categories handled safely.

### 5. Train/Test Split
Data is divided into:
- 80 percent training  
- 20 percent testing  

Datasets are cached to improve performance.

---

## Baseline Models
Four algorithms are trained and compared:
- Logistic Regression  
- Decision Tree  
- Random Forest  
- Gradient Boosted Trees  

---

## Evaluation Metrics
Models are evaluated using:
- Accuracy  
- Precision  
- Recall  
- F1 score  
- ROC curve  
- Precision–Recall curve  
- Confusion matrix  

---

## Hyperparameter Tuning
Cross-validation with parameter grids is used to improve model performance while balancing computational cost.

---

## Feature Importance
Tree-based models provide importance rankings that help identify which attributes most influence arrest predictions.

---

## Scalability Experiments

### Strong Scaling
- Fixed dataset size  
- Increasing compute resources  

### Weak Scaling
- Data size increases with resources  

### Bottleneck Identification
Measures time spent in:
- feature preparation  
- model training  

### Cost vs Performance
Estimates trade-offs between runtime and infrastructure usage.

---

## Tableau Dashboards
The system exports four datasets for visualization.

### Dashboard 1 – Data Quality
- missing values  
- completeness  
- distribution statistics  

### Dashboard 2 – Model Performance
- accuracy  
- precision  
- recall  
- F1  
- feature importance  

### Dashboard 3 – Business Insight
- crime patterns  
- districts  
- arrest trends  

### Dashboard 4 – Scalability
- runtime vs partitions  
- weak scaling behaviour  
- cost relationships  

---

