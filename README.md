# bank_fraud_DETECTION

💳 Credit Card Fraud Detection using Machine Learning

This project focuses on detecting fraudulent credit card transactions using a Random Forest Classifier. The dataset contains anonymized transaction features (V1–V28), along with transaction amount and class labels indicating whether a transaction is fraud or not.

The main goal is to build a machine learning model that can accurately classify fraud transactions while handling the highly imbalanced nature of fraud datasets.
📌 Features of the Project
Loads and analyzes credit card transaction dataset
Handles missing values check
Normalizes transaction amount feature
Drops unnecessary columns like Time and id
Splits dataset into training and testing sets
Applies feature scaling using StandardScaler
Trains a Random Forest Classifier
Performs 5-Fold Cross Validation using F1-score

Evaluates performance using:
Accuracy Score
Confusion Matrix
Classification Report
ROC-AUC Score

Visualizes results using:
Confusion Matrix Heatmap
Feature Importance Bar Plot
ROC Curve

🛠️ Technologies Used
Python
Pandas
NumPy
Matplotlib
Seaborn
Scikit-learn

📂 Dataset
The dataset used is creditcard.csv, which contains:
V1 - V28 → anonymized transaction features
Amount → transaction amount
Class → target label
0 = Normal Transaction
1 = Fraud Transaction
⚠️ Note: Fraud cases are extremely rare compared to normal transactions, making this a highly imbalanced classification problem. 

ML FRAUD DETECTION PROJECT
⚙️ Model Used
🌲 Random Forest Classifier
Random Forest is an ensemble learning technique that combines multiple decision trees to improve classification accuracy and reduce overfitting.
Model Parameters used:
n_estimators = 20
max_depth = 10
min_samples_split = 5
random_state = 42

📊 Evaluation Metrics
The project evaluates model performance using:
Accuracy Score
Confusion Matrix
Precision, Recall, F1-score
ROC Curve
ROC-AUC Score
Cross Validation (F1 Score)

📈 Output Visualizations
The project generates:
Confusion Matrix Heatmap
Feature Importance Ranking Graph
ROC Curve Plot
