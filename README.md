# 🏡 House Price Prediction – Ames Housing Dataset  

## 📌 Project Overview  
This project is my **first end-to-end machine learning project**, where I work on predicting house prices using the **Ames Housing dataset**.  
The goal is to explore the data, clean and preprocess it, and then build ML models to predict house sale prices.  

---

## 📊 Dataset  
- **Dataset:** Ames Housing Dataset (train.csv & test.csv from Kaggle).  
- **Shape:** ~1,460 rows × 80 features.  
- **Type:** Tabular data with both numerical and categorical features.  

---

## 🛠️ Work Done So Far  

### 1. Missing Value Analysis  
- Identified **19 columns with missing values**.  
- Some columns had a very high percentage of missing values (e.g., `PoolQC`, `MiscFeature`, `Alley`, `Fence`).  

| Column        | Missing Values |
|---------------|----------------|
| PoolQC        | 1453 |
| MiscFeature   | 1406 |
| Alley         | 1369 |
| Fence         | 1179 |
| MasVnrType    | 872 |
| FireplaceQu   | 690 |
| LotFrontage   | 259 |
| GarageYrBlt   | 81 |
| GarageCond    | 81 |
| GarageType    | 81 |
| GarageFinish  | 81 |
| GarageQual    | 81 |
| BsmtFinType2  | 38 |
| BsmtExposure  | 38 |
| BsmtQual      | 37 |
| BsmtCond      | 37 |
| BsmtFinType1  | 37 |
| MasVnrArea    | 8  |
| Electrical    | 1  |

---

### 2. Imputation Strategy  
- **Mode** → for categorical features.  
- **Mean** → for normally distributed numerical features.  
- **Median** → for skewed numerical features (sensitive to outliers).  
- **Binary encoding (0/1)** → for presence/absence features (e.g., Pool or no Pool).  

---

## 🚀 Next Steps  
- Convert categorical variables into numerical (encoding).  
- Perform Exploratory Data Analysis (EDA) with plots.  
- Train baseline models (Linear Regression, Ridge, Lasso).  
- Experiment with tree-based models (Random Forest, Gradient Boosting, XGBoost).  
- Compare performance using metrics like RMSE.  

---

## 📖 Learnings So Far  
- Handling missing values using different strategies.  
- Understanding dataset description (`data_description.txt`) to interpret features.  
- Realizing that **data preprocessing takes more time than model building**.  

---
