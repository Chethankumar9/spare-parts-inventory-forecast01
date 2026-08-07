# Spare Parts Inventory Forecasting

* Client: New X Services
* Project Reference: PM-PR-0027

# Project Overview

This project is a Machine Learning-based 'Spare Parts Inventory Forecasting System' developed for New X Services.

The objective is to forecast future spare parts demand so that service centres can maintain optimal inventory levels, reduce overstocking costs, avoid stockouts, and move towards 'Just-In-Time (JIT)' inventory management.

# Business Problem

Service centres face challenges in maintaining the right amount of spare parts inventory.

* Overstocking increases inventory holding costs.
* Understocking can lead to spare-part unavailability.
* Unavailability of required parts can affect service quality.
* Accurate demand forecasting can help service centres plan inventory in advance.

# Project Goal

Build a predictive Machine Learning model to forecast spare parts demand and support 'JIT inventory standards*.

# Data Source

The project data was extracted from a 'remote MySQL database'.

The notebook connects to the database using:
MySQL
Py MySQL
SQL Alchemy
Pandas

The service data table was used for analysis and model development.

# Exploratory Data Analysis

The following analysis was performed:

* Dataset shape
* Data types
* Missing-value analysis
* Duplicate-row analysis
* Unique-value analysis
* Top demanded spare parts
* Top vehicle models serviced
* KM reading distribution
* Monthly spare-parts demand trends
The analysis helped identify important patterns in spare-parts usage and demand.

# Data Pre-processing:
  The following Pre-processing and feature-engineering steps were performed:

# Missing Values
Rows containing missing values were removed.

# Date Feature Engineering
 `invoice date` and `job_ card_ date` were converted into datetime format.

The following features were created:

* Invoice Year
* Invoice Month
* Invoice Day
* Invoice Day of Week
* Days to Invoice

#Categorical Encoding
Label Encoding was applied to high-cardinality categorical columns:
* Business Partner Name
* Vehicle Model
* Spare Part / Invoice Line Text

#Demand Aggregation
Raw transactional data was aggregated at the:
Month + Vehicle Model + Spare Part
level.
The target variable was:
Demand = number of spare-part transactions
Average KM reading was also calculated for the aggregated data.

# Machine Learning Models
Four regression models were trained and compared:

1. Linear Regression
2. Decision Tree Regressor
3. Random Forest Regressor
4. Gradient Boosting Regressor

# Model Evaluation
The models were evaluated using regression metrics:
* MAE — Mean Absolute Error
* RMSE — Root Mean Squared Error
* R² Score

#Model Comparison

| Model             |                 MAE |                RMSE |                  R² |
| ----------------- | ------------------: | ------------------: | ------------------: |
| Linear Regression |            2.5823   |              4.8612 |              0.0369 |
| Decision Tree     |              1.4416 |              3.2857 |              0.5600 |
| Random Forest     |              1.2134 |              2.3941 |              0.7664 |
| Gradient Boosting |               2.0259|              3.9203 |              0.3737 |

#Final Model
The notebook selects 'Random Forest Regressor' as the final model.
The final model is used to generate the next-month spare-parts demand forecast.
The numerical MAE, RMSE and R² values should be updated from the model output shown in the notebook.

# Feature Importance
Random Forest feature importance was analyzed to understand which variables contributed most to demand prediction.

The features used by the model were:
* Invoice Year
* Invoice Month
* Vehicle Model
* Spare Part
* Average KM
Feature importance was visualized using a bar chart.

#Next-Month Demand Forecasting
The final Random Forest model is used to forecast demand for the upcoming month.
The forecasting process:

```text
Historical Data
      ↓
Monthly Demand Aggregation
      ↓
Feature Engineering
      ↓
Random Forest Model
      ↓
Next Month Forecast
      ↓
Predicted Spare Parts Demand
```

The system creates forecasting inputs using unique:
* Vehicle Model
* Spare Part
* Average KM


#Technologies Used

# Programming Language
* Python

# Data Analysis
* Pandas
* NumPy

#Data Visualization
* Matplotlib
* Seaborn

# Database
* MySQL
* PyMySQL
* SQLAlchemy

# Machine Learning
* Scikit-learn

# Models
* Linear Regression
* Decision Tree Regressor
* Random Forest Regressor
* Gradient Boosting Regressor


# Challenges Faced

# 1. SQL Data Extraction
The dataset was stored in a remote MySQL database, so a proper database connection using SQLAlchemy and PyMySQL was required.

# 2. Date Feature Engineering
The invoice and job-card dates had to be converted into meaningful numerical features.

#3. Demand Aggregation
Raw transactional records had to be converted into a monthly demand dataset based on spare part and vehicle model.

# 4. High-Cardinality Categorical Variables
Business partners, vehicle models, and spare-part descriptions contained many unique values and required encoding.

# 5. Model Selection
Since this is a regression/forecasting problem, multiple regression algorithms were compared using MAE, RMSE, and R².

#6. Large Dataset
The project contains more than 28,000 records, requiring efficient data processing and model training.

# Business Impact
The forecasting solution can help service centres:
* Plan spare-parts inventory in advance
* Reduce overstocking
* Reduce the risk of stockouts
* Improve spare-part availability
* Support Just-In-Time inventory management
* Improve service quality
* Potentially reduce inventory-related costs


