## Credit Risk Prediction Model

This project implements an end-to-end machine learning pipeline to predict loan approval outcomes based on applicant financial and demographic data.

The workflow includes data preprocessing, feature engineering, model training, and evaluation across multiple classification algorithms to identify the most effective approach.

### Key Features
- Data preprocessing with missing value imputation (mean/mode)
- Categorical encoding using Label Encoding and One-Hot Encoding
- Feature scaling and transformation
- Feature engineering (e.g., polynomial/squared features)
- Model training and comparison:
  - Logistic Regression
  - K-Nearest Neighbors (KNN)
  - Naive Bayes
- Evaluation using accuracy, precision, recall, and F1-score

### Tech Stack
- Python
- pandas, NumPy
- scikit-learn
- matplotlib / seaborn (if used)

### Goal
To build a reliable classification model for loan approval prediction while demonstrating a complete ML workflow from raw data to evaluated models.

### Future Improvements
- Hyperparameter tuning (GridSearchCV)
- Cross-validation for robust evaluation
- Deployment as a web API (Flask/FastAPI)
- Integration with real-world financial datasets
