# Lung Cancer Prediction

This project focuses on predicting the likelihood of lung cancer based on survey data using **machine learning techniques**. The goal is to analyze patient health attributes, identify correlations with lung cancer risk, and build predictive models that can support early detection.

## 📂 Dataset
The dataset used is `survey lung cancer.csv`, which contains patient records with various attributes such as:
- Age
- Gender
- Smoking habits
- Coughing and wheezing symptoms
- Shortness of breath
- Fatigue
- Alcohol consumption
- Other lifestyle/health-related factors

The target variable is whether the patient is likely to have **Lung Cancer (YES/NO)**.

## ⚙️ Project Workflow
1. **Data Preprocessing**
   - Handling missing values (if any)
   - Encoding categorical variables
   - Feature scaling/normalization

2. **Exploratory Data Analysis (EDA)**
   - Distribution of patient attributes
   - Correlation heatmaps
   - Visualizations of symptoms vs. cancer likelihood

3. **Model Development**
   - Implemented various machine learning models including:
     - Logistic Regression
     - Random Forest
     - Decision Tree
     - Support Vector Machine (SVM)
     - K-Nearest Neighbors (KNN)
   - Hyperparameter tuning for better performance

4. **Model Evaluation**
   - Accuracy
   - Precision
   - Recall
   - F1-score
   - Confusion Matrix

## 🛠️ Tech Stack
- Python
- Pandas, NumPy
- Scikit-learn
- Matplotlib, Seaborn
- Imbalanced-learn
- LightGBM

## 🚀 How to Run
1. Clone the repository:
   ```bash
   git clone https://github.com/your-username/lung-cancer-prediction.git
   cd lung-cancer-prediction
   ```

2. Install required dependencies:
   ```bash
   pip install -r requirements.txt
   ```

3. Run the Jupyter Notebook:
   ```bash
   jupyter notebook lung-cancer-prediction-98.ipynb
   ```

## 🎯 Objective
To build a reliable predictive model that can assist healthcare professionals in **early detection of lung cancer**, potentially improving treatment outcomes and survival rates.
