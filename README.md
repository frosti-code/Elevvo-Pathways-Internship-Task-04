💳 Loan Approval Prediction using Machine Learning

This project builds a binary classification model to predict whether a loan application will be approved or rejected, using personal and financial data from applicants.

📌 Objective

- Use the Loan Approval Prediction dataset.
- Predict the binary target: Approved** vs **Rejected.
- Handle missing values and encode categorical variables.
- Train a model on imbalanced data and evaluate using precision, recall, and F1-score.

📊 Dataset Overview

The dataset includes the following features:

- `education`, `self_employed`, `no_of_dependents`
- `income_annum`, `loan_amount`, `loan_term`
- Asset values: `residential_assets_value`, `commercial_assets_value`, `luxury_assets_value`, `bank_asset_value`
- `cibil_score` (credit score)
- Target: `loan_status` → `Approved` or `Rejected`

🧰 Tools & Libraries

- Python 
- pandas
- scikit-learn
- seaborn + matplotlib (for visualizations)

🔍 Steps Performed

1. Data Loading: Loaded dataset using pandas
2. Data Cleaning:
   - Removed `loan_id`
   - Handled missing values using forward fill
3. Categorical Encoding:
   - Label encoded all object-type columns including the target
4. Train/Test Split:
   - 80/20 split with stratification to preserve class distribution
5. Model Training :
   - Used RandomForestClassifier with `class_weight='balanced'` to handle imbalance
6. Prediction & Evaluation:
   - Used `classification_report` for precision, recall, and F1-score
   - Confusion matrix heatmap to visualize performance

📈 Results

Example metrics (will vary depending on data):

- Precision (Approved)
- Recall (Approved)
- F1-Score (Approved)
- Confusion Matrix: Clearly shows how many correct and incorrect predictions were made.

Model performs well even on imbalanced data due to class weighting and proper evaluation.

🧠 Key Takeaways

- Handling imbalanced data is crucial for binary classification.
- Using F1-score instead of just accuracy gives better insights.
- Random Forest is robust and works well with mixed feature types.
- Preprocessing (missing values + encoding) plays a critical role in pipeline.

✅ Future Improvements

- Test with models like Logistic Regression, XGBoost or SMOTE + LightGBM
- Build a web UI using Streamlit for interactive predictions
- Add feature selection to remove irrelevant columns

👨‍💻 Author

Muhammad Mustaqeem Javed — AI/ML Intern  
