Project Title:
 Software Defect Prediction Using Machine Learning

This project focuses on predicting software defects using Machine Learning techniques and software engineering metrics. The main goal is to identify whether a software module is defective or not based on different code-related features.

The project covers the complete Machine Learning workflow including:

- Data preprocessing
- Exploratory Data Analysis (EDA)
- Handling imbalanced data
- Model training and evaluation
- Hyperparameter tuning
- Feature importance analysis
- Model explainability using SHAP


 Project Objective

Software defects increase maintenance cost and reduce software quality. Detecting defects early helps improve software reliability and reduces development effort.

This project aims to:
- Predict software defects accurately
- Compare different Machine Learning models
- Improve performance using hyperparameter tuning
- Understand feature impact using explainable AI techniques



 Dataset Information

The dataset contains multiple software engineering metrics such as:

- Lines of Code
- Cyclomatic Complexity
- Number of Functions
- Number of Classes
- Code Churn
- Test Coverage
- Commit Frequency
- Duplication Percentage
- Static Analysis Warnings
- Depth of Inheritance
- Coupling Between Objects
- and more

 Dataset Size
- 60,000 rows
- 23 columns



Technologies Used

| Category | Tools |
| Programming Language | Python |
| Data Analysis | Pandas, NumPy |
| Visualization | Matplotlib, Seaborn |
| Machine Learning | Scikit-learn, XGBoost |
| Imbalanced Data Handling | SMOTE |
| Explainability | SHAP |
| Hyperparameter Tuning | RandomizedSearchCV |
| IDE | VS Code / Jupyter Notebook |



 Machine Learning Models Used

The following models were trained and compared:

- Logistic Regression
- Decision Tree Classifier
- Random Forest Classifier
- Gradient Boosting Classifier
- XGBoost Classifier
- K-Nearest Neighbors (KNN)
- Naive Bayes
- Support Vector Machine (SVM)



Exploratory Data Analysis (EDA)

Performed analysis includes:

- Dataset overview
- Statistical summary
- Missing value checking
- Duplicate value checking
- Target variable distribution
- Correlation heatmap
- Boxplots for numerical features


 Handling Imbalanced Data

The dataset was highly imbalanced, which could affect model performance.

To solve this issue, SMOTE (Synthetic Minority Oversampling Technique) was applied to balance the classes before training.



 Model Evaluation Metrics

The models were evaluated using:

- Accuracy
- Precision
- Recall
- F1 Score
- Balanced Accuracy
- ROC-AUC Score
- Confusion Matrix



 Hyperparameter Tuning

Hyperparameter tuning was performed using:

- RandomizedSearchCV
- StratifiedKFold Cross Validation
- ML Pipelines

The following models were tuned:

- Random Forest
- Gradient Boosting
- XGBoost



 Best Performing Model

 Selected Model
XGBoost Classifier

 Performance
- Accuracy: ~90%
- ROC-AUC Score: ~0.947

XGBoost performed better compared to other models in terms of overall balance between accuracy, recall, precision, and ROC-AUC score.



 Visualizations Included

The project contains several visualizations such as:

- Target Variable Distribution
- Correlation Heatmap
- ROC Curve Comparison
- Confusion Matrices
- Accuracy Comparison Graph
- F1 Score Comparison
- Feature Importance Plot
- SHAP Summary Plot



 Feature Importance

Some of the most important features identified were:

- Static Analysis Warnings
- Cyclomatic Complexity
- Test Coverage
- Commit Frequency
- Depth of Inheritance



 Model Explainability Using SHAP

SHAP was used to explain model predictions and understand how different features influence the final output.

This helped identify:
- Which features contribute most to defect prediction
- Positive and negative feature impact
- Overall model behavior



 Project Structure

```bash
SOF ML/
│
├── .venv/
│
├── Data/
│   └── software_defect_prediction_dataset.csv
│
├── final_model.pkl
├── scaler.pkl
├── README.md
├── software defect prediction.ipynb
```



 How to Run the Project

Clone the Repository

```bash
git clone https://github.com/Sanjayduduka45/Software-Defect-Prediction-Using-Machine-Learning-.git
```

### Navigate to the Project Folder

```bash
cd Software-Defect-Prediction-Using-Machine-Learning-
```

 Install Required Libraries

```bash
pip install numpy pandas matplotlib seaborn scikit-learn xgboost imbalanced-learn shap scipy
```

 Run the Notebook

Open the notebook file:

```bash
software defcet prediction.ipynb
```

using Jupyter Notebook or VS Code.


# Saved Files

| File | Description |
|---|---|
| final_model.pkl | Trained machine learning model |
| scaler.pkl | Saved scaler object |
| software defect prediction.ipynb | Main notebook |
| software_defect_prediction_dataset.csv | Dataset |



 Key Learnings

This project helped in understanding:

- End-to-end Machine Learning workflow
- Handling imbalanced datasets
- Feature engineering and preprocessing
- Hyperparameter tuning
- Model evaluation techniques
- Explainable AI using SHAP
- Building ML pipelines


Author
 Sanjay Duduka

GitHub Repository:
https://github.com/Sanjayduduka45/Software-Defect-Prediction-Using-Machine-Learning-



Conclusion

This project demonstrates a complete Machine Learning pipeline for software defect prediction using multiple classification algorithms, hyperparameter tuning, feature importance analysis, and explainable AI techniques.