# Heart Disease Prediction with Explainable AI (XAI)

This project focuses on predicting the likelihood of heart disease using **machine learning** and explaining the model’s decisions with **SHAP (SHapley Additive exPlanations)** and **LIME (Local Interpretable Model-agnostic Explanations)**.

## 📌 Overview
Heart disease is one of the leading causes of death globally. Building interpretable machine learning models can assist healthcare professionals in making better diagnostic decisions.  
This project uses the **Heart Attack Prediction dataset** to:
- Preprocess data and scale features.
- Train a **Random Forest Classifier**.
- Evaluate performance with standard metrics.
- Apply **SHAP** and **LIME** for model interpretability.

## 🛠️ Skills Demonstrated
- Data preprocessing & exploratory analysis with **Pandas, NumPy**  
- Model training with **Scikit-learn**  
- Evaluation with **classification metrics & confusion matrix**  
- Model interpretability with **SHAP** (summary plots, force plots, decision plots, waterfall plots)  
- Model interpretability with **LIME** (local explanations for individual predictions)  
- Visualization using **Matplotlib & Seaborn**  

## 📂 Dataset
Dataset used: [Heart Attack Analysis & Prediction Dataset](https://www.kaggle.com/datasets/rashikrahmanpritom/heart-attack-analysis-prediction-dataset)

## 🚀 Workflow
1. Load and explore dataset  
2. Preprocess data (scaling, train/test split)  
3. Train **Random Forest Classifier**  
4. Evaluate model performance  
5. Apply **SHAP** and **LIME** for explainability  

## 📊 Results
- Achieved high accuracy with Random Forest.  
- SHAP and LIME visualizations provided insights into which features contributed most to predictions, both globally and locally.  

## 🔮 Future Improvements
- Compare different ML models (Logistic Regression, XGBoost, Neural Nets).  
- Hyperparameter tuning for optimization.  
- Deployment as a simple web app using **Streamlit** or **Flask**.  

## 📦 Requirements
- Python 3.8+  
- pandas, numpy, scikit-learn, shap, lime, matplotlib, seaborn, graphviz  

Install dependencies:
```bash
pip install -r requirements.txt
