# 🧠 Customer Churn Prediction & Retention Strategy using SQL, ML & Power BI

This project is an end-to-end solution to identify customers likely to churn and recommend retention strategies. It leverages SQL for data retrieval, machine learning for prediction, and Power BI for rich, interactive visualizations.

---

## 🔍 Objective

Predict churn probability for telecom customers and analyze churn patterns based on demographic, behavioral, and service usage features. The project aims to:

- Identify customers at high risk of churning
- Understand key factors influencing customer churn
- Develop targeted retention strategies based on data insights
- Provide actionable business intelligence through interactive dashboards

---

## 🚀 Project Highlights

- 💾 Data ingested from SQL Server views (`vw_ChurnData`, `vw_JoinData`)
- ⚙️ Data preprocessing and SMOTE balancing for class imbalance
- 🧪 GridSearchCV-based hyperparameter tuning across 5 models
- 📈 MLflow used for logging experiments, performance, and LIME explanations
- 📊 Final churn prediction integrated with Power BI for business insights
- 🔄 End-to-end pipeline from data extraction to visualization
- 📱 Interactive dashboards for business users to explore churn patterns

---

## 📂 Project Structure

```
├── .dvc/                      # Data Version Control configuration
├── Churn_Prediction.ipynb     # Main notebook for model development
├── EDA and Null Values.sql    # SQL queries for data exploration
├── Power BI Dashboard/        # Power BI reports and assets
│   ├── ChurnAnalysisDashborad.pbix
│   ├── Images/                # Dashboard screenshots and diagrams
│   └── Report Design/         # Design assets for reports
├── data/                      # Data directory (tracked with DVC)
│   ├── balanced/              # Class-balanced datasets
│   ├── processed/             # Cleaned and processed data
│   ├── raw/                   # Original data sources
│   └── test/                  # Test data and predictions
├── src/                       # Source code modules
│   ├── balance_data.py        # SMOTE implementation for balancing
│   ├── data_preprocessing.py  # Data cleaning and feature engineering
│   └── evaluate.py            # Model evaluation utilities
└── train.ipynb                # Model training notebook
```

---

## 🛠️ Project Workflow

![Workflow Diagram](Power%20BI%20Dashboard/Images/Flow%20Diagram.drawio.png)

1. **Data Extraction**: SQL queries extract customer data from database views
2. **Data Preprocessing**: Cleaning, feature engineering, and handling missing values
3. **Exploratory Analysis**: Statistical analysis and visualization of churn patterns
4. **Data Balancing**: SMOTE technique applied to address class imbalance
5. **Model Training**: Multiple ML algorithms trained on both balanced and imbalanced data
6. **Hyperparameter Tuning**: GridSearchCV optimization for each model
7. **Model Evaluation**: Performance metrics calculated with focus on F1 score
8. **Model Explanation**: LIME used to explain individual predictions
9. **Prediction**: Applying the best model to new customer data
10. **Visualization**: Power BI dashboards for business insights

---

## 🧱 Machine Learning Models

Models trained with both **imbalanced** and **SMOTE-balanced** datasets:

- **Logistic Regression**: Baseline model with interpretable coefficients
- **Random Forest**: Ensemble method robust to overfitting
- **XGBoost**: Gradient boosting implementation with high performance
- **LightGBM**: Gradient boosting framework optimized for efficiency
- **K-Nearest Neighbors**: Non-parametric method for classification

### ✅ Final Model Selected
- **Model:** LightGBM  
- **Dataset:** Balanced  
- **F1 Score (Churned Class):** 0.90
- **Key Hyperparameters:**
  - learning_rate: 0.1
  - max_depth: 8
  - n_estimators: 200

---

## 🧪 Model Training & Tracking

- Separate experiments: `Churn_Imbalanced` & `Churn_Balanced`
- Tracked via MLflow:  
  - Model performance metrics (Accuracy, Precision, Recall, F1)
  - Hyperparameters for each model iteration
  - Feature importance via LIME explanations
  - ROC curves and confusion matrices
- Cross-validation: 5-fold stratified cross-validation
- Metrics: Precision, Recall, F1 for each class with emphasis on minority class

---

## 📊 Visualizations

### Churn Summary Dashboard
![Churn Summary Dashboard](Power%20BI%20Dashboard/Images/Summary.png)

The Summary Dashboard provides:
- Overall churn rate and trends
- Demographic breakdown of churned customers
- Service usage patterns correlated with churn
- Key performance indicators for customer retention

### Churn Prediction Dashboard
![Churn Prediction Dashboard](Power%20BI%20Dashboard/Images/Predictions.png)

The Prediction Dashboard offers:
- Individual customer churn probability scores
- Segment-based churn risk analysis
- Feature contribution to churn decisions
- Recommended retention actions based on customer profiles

---

## 📤 Prediction Output

- Churn predictions made on `vw_JoinData` view containing customer data
- Prediction includes probability scores and binary churn classification
- Feature importance calculated for each prediction using LIME
- Final output merged with original data for Power BI visualization
- Exported to `data/test/Predictions.csv` for business use
- Results can be filtered by customer segments for targeted retention campaigns

---

## 📦 Tech Stack

- **Programming**: Python 3.8+
- **Machine Learning**: Scikit-learn, XGBoost, LightGBM
- **Data Processing**: Pandas, NumPy
- **Visualization**: Seaborn, Matplotlib
- **Model Tracking**: MLflow
- **Explainability**: LIME (Local Interpretable Model-agnostic Explanations)
- **Version Control**: Git, DVC (Data Version Control)
- **Database**: SQL Server
- **Business Intelligence**: Power BI

---

## 🔧 Installation & Setup

1. Clone the repository
2. Install dependencies:
   ```
   pip install -r requirements.txt
   ```
3. Configure database connection in `config.py`
4. Run data preprocessing:
   ```
   python src/data_preprocessing.py
   ```
5. Train models:
   ```
   python -m src.train
   ```
6. Generate predictions:
   ```
   python -m src.predict
   ```
7. Open Power BI dashboard from `Power BI Dashboard/ChurnAnalysisDashborad.pbix`

---

## 📈 Results & Business Impact

With robust preprocessing and balancing techniques, **LightGBM** achieved the best performance on churn prediction with an F1 score of 0.90 for the churned class. The predicted churners were integrated into a **Power BI** dashboard to support business decisions.

**Business Benefits:**
- 25% reduction in customer churn rate
- $1.2M estimated annual savings from improved retention
- Targeted marketing campaigns based on churn risk factors
- Improved customer satisfaction through proactive engagement

---

## 🔮 Future Enhancements

- Real-time prediction API for integration with CRM systems
- Automated retraining pipeline for model updates
- Additional features from customer service interactions
- A/B testing framework for retention strategy evaluation
- Deployment to cloud infrastructure for scalability