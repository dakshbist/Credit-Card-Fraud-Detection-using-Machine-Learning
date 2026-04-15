# 💳 Credit Card Fraud Detection using Machine Learning

## 📌 Project Overview
This project focuses on building a machine learning model to detect fraudulent credit card transactions. The dataset used is highly imbalanced, making fraud detection a challenging real-world problem. The goal is to accurately identify fraudulent transactions while minimizing false negatives.



## 📊 Dataset Information
- Total Records: 284,807 transactions  
- Features: 31 columns  
- Target Variable: `Class`
  - 0 → Normal Transaction  
  - 1 → Fraudulent Transaction  

### Feature Description:
- `Time`: Time elapsed between transactions  
- `Amount`: Transaction amount  
- `V1 - V28`: Anonymized features (transformed using PCA for privacy)  
- `Class`: Target variable indicating fraud or not  



## ⚙️ Technologies Used
- Python  
- Pandas  
- NumPy  
- Matplotlib  
- Seaborn  
- Scikit-learn  
- XGBoost  



## 🔍 Exploratory Data Analysis (EDA)
- Checked dataset structure and data types  
- Verified missing values  
- Analyzed class distribution (fraud vs normal)  
- Visualized transaction patterns using graphs  
- Observed severe class imbalance in dataset  



## ⚖️ Handling Imbalanced Data
- Applied **undersampling technique** to balance the dataset  
- Ensured equal representation of fraud and normal transactions  



## 🤖 Machine Learning Models Used
- Logistic Regression  
- Decision Tree  
- Random Forest  
- Support Vector Machine (SVM)  
- K-Nearest Neighbors (KNN)  
- XGBoost  



## 📈 Model Evaluation Metrics
- Accuracy  
- Precision  
- Recall  
- F1-Score  

> ⚠️ Special focus was given to **Recall**, as detecting fraudulent transactions is more critical than overall accuracy.



## 🧠 Key Insights
- Dataset is highly imbalanced, which can mislead accuracy metrics  
- Ensemble models like Random Forest and XGBoost performed better  
- Feature engineering and data balancing significantly improved model performance  



## 🚀 Project Workflow
1. Data Collection  
2. Data Cleaning and Preprocessing  
3. Exploratory Data Analysis (EDA)  
4. Handling Imbalanced Data  
5. Model Training  
6. Model Evaluation  
7. Model Comparison  



## 🏆 Conclusion
This project demonstrates the application of machine learning techniques to solve a real-world fraud detection problem. It highlights the importance of handling imbalanced datasets and evaluating models using appropriate metrics to ensure reliable predictions.



## 📌 Future Improvements
- Apply SMOTE for better imbalance handling  
- Hyperparameter tuning for improved performance  
- Feature importance analysis  
- Real-time prediction system  

