# 🏡 House Price Prediction – Machine Learning Project

This project predicts **house sale prices** using advanced regression techniques on the Kaggle **House Prices Dataset**.  
It includes data cleaning, preprocessing, model training, evaluation, and generating a final `submission.csv` for Kaggle.

## 📌 Project Overview  
The objective is to build a machine learning model that can **accurately estimate the sale price of homes** based on various housing features.

## 📂 Repository Structure  
```
House-Price-Predict/
│
├── data/
│   ├── train.csv
│   ├── test.csv
│   └── submission.csv
│
├── notebooks/
│   └── house_price.ipynb
│
├── README.md
└── requirements.txt (optional)
```

## 🔧 Technologies Used  
- Python  
- Pandas  
- NumPy  
- Scikit-Learn  
- LabelEncoder / StandardScaler  
- Linear Regression  

## 🧹 Data Preprocessing  
- Combined datasets  
- Removed columns with >45% missing values  
- Filled numeric missing values using Median  
- Filled categorical missing values using Mode  
- Label Encoding applied to object columns  
- Scaled numerical features using StandardScaler  

## 🤖 Model Training  
A baseline **Linear Regression** model was trained and evaluated using train-test split.

## 📊 Evaluation (RMSLE)  
Achieved **RMSLE ≈ 0.16** on validation data.

## 📁 Kaggle Submission  
A final `submission.csv` file is generated for Kaggle containing predicted house prices.

## 🚀 How to Run  
1. Clone the repository  
2. Open the notebook  
3. Run all cells in `house_price.ipynb`

## 🙌 Acknowledgements  
- Kaggle – House Prices Dataset  
- Scikit-Learn Documentation  
