# Intelligent Decision Support System (IDSS) - Walmart Retail Analytics

## Situation & Task
Retail businesses often struggle with demand forecasting, inventory optimization, and decision-making due to large volumes of sales data. This End-to-End Intelligent Decision Support System (IDSS) was developed for **Walmart Retail Analytics** across **421,570 historical weekly sales records** (45 stores, 81–99 departments) to improve forecasting accuracy and automate inventory management.

### Core Objectives
* Analyze historical Walmart sales, seasonality, and promotional markdown data
* Forecast future weekly sales using Machine Learning models
* Generate automated store-department inventory recommendations
* Centralize data in MS SQL Server and build interactive Power BI dashboards

## Action (Tech Stack & Project Workflow)
* **Tech Stack:** Python (Pandas, NumPy, Scikit-learn, XGBoost, Matplotlib, Seaborn) | MS SQL Server | Power BI
* **Machine Learning Models:** Linear Regression (`StandardScaler` pipeline), Random Forest Regressor, and XGBoost Regressor
* **End-to-End Workflow:**
  1. Data Collection & Merging (`train.csv`, `features.csv`, `stores.csv`)
  2. Data Preprocessing & Exploratory Data Analysis (EDA)
  3. Time-Series Feature Engineering (`lag_1w`, `lag_4w`, `lag_52w`, `Rolling_4W_Mean`, `Rolling_12W_Mean`)
  4. Model Training, Hyperparameter Tuning & Validation
  5. Weekly Sales Forecasting (`$1.38B` forecast volume)
  6. Rule-Based Inventory Decision Support (`dss_engine` risk classification)
  7. MS SQL Server Database Integration & Analytical Querying
  8. 4-Page Interactive Power BI Dashboard (*Executive Overview*, *Sales & Store Analysis*, *Demand Forecasting*, *Inventory Risk Analysis*)

## Result & Key Insights
* **High-Accuracy Sales Forecasting:** **Random Forest** (`R² = 0.9828`, `MAE = $1,248.14`) and **XGBoost** (`R² = 0.9828`, `RMSE = $2,706.38`) outperformed the Linear Regression baseline (`R² = 0.9759`), driven primarily by `lag_1w` and `Rolling_4W_Mean`.
* **Business & Retail Insights:** Analyzed **$6.60B** in historical sales across 45 stores, quantifying holiday sales uplift (`$16,252.95` vs. `$15,609.21` weekly average) and identifying Store Type **A** and Departments **92**, **95**, and **38** as top revenue contributors.
* **Automated Inventory Optimization:** Classified **88,792** store-department forecasts into **Optimal Stock (75.22%)**, **Low Demand (14.46%)**, **High Demand (9.15%)**, and **Stockout Risk (1.17%)** alerts to support proactive replenishment decisions.

## Repository Structure
* `Notebooks/Notebook1_Cleaning_EDA_FE.ipynb` - Data merging, EDA, and lag/rolling feature engineering
* `Notebooks/Notebook2_ML.ipynb` - Linear Regression, Random Forest, and XGBoost training & evaluation
* `Notebooks/Notebook3_IDSS.ipynb` - Inventory optimization engine and DSS alert generation
* `SQL/Major_Project_IDSS.sql` - MS SQL Server analytical queries for holiday, seasonality, YoY growth, and stock alerts
* `Presentation/IDSS_MajorProject_Presentation.pptx` - Architecture, model validation, SQL outputs, and 4-page Power BI walkthrough

## Author
**Mohd Faisal Khan**  
M.Sc. Artificial Intelligence & Machine Learning — Jamia Millia Islamia[cite: 87, 88, 92, 95, 96, 99, 100, 102, 104, 108, 109, 114, 115, 116]
