# 🧬 Decision Tree Classification on Breast Cancer Dataset

## 📒 Overview

This project applies a **Decision Tree Classifier** to predict malignant vs. benign tumors from the Breast Cancer dataset.  
The notebook covers data preprocessing, feature engineering, model training, comparative analysis, and parameter tuning (via Grid Search and cross-validation).

***

## 🎯 Objectives

- Load and preprocess Breast Cancer dataset (CSV-based).
- Perform Exploratory Data Analysis (EDA) on features and target distribution.
- Train and evaluate a Decision Tree Classifier using scikit-learn.
- Optimize hyperparameters with Grid Search and cross-validation.
- Visualize tree structure, feature importance, and confusion matrix.

***

## ⚙️ Technologies Used

| Category         | Libraries/Tools        |
|------------------|-----------------------|
| Language         | Python (Jupyter, Colab)|
| Data Handling    | pandas, numpy         |
| Visualization    | matplotlib, seaborn   |
| ML/Modeling      | scikit-learn          |

***

## 📊 Methodology

1. **Data Import & EDA**
   - Load BreastCancer.csv file.
   - Summarize features and target distribution (`ClassMalignant`).
   - Visualize feature histograms, outlier detection, and basic correlations.

2. **Data Preparation**
   - Encode categorical variables with pd.get_dummies.
   - Handle missing values and normalize/standardize data if needed.

3. **Model Building**
   - Train/test split (commonly 80:20 or 70:30).
   - Fit `DecisionTreeClassifier` and evaluate accuracy, precision, recall, F1.
   - Plot tree structure and visualize important features.

4. **Hyperparameter Tuning**
   - Optimize depth, min_samples_split, and min_samples_leaf using GridSearchCV, StratifiedKFold, and ROC AUC scoring.
   - Identify best parameters and corresponding performance metrics.
   - Visualize grid search results.

5. **Model Evaluation & Visualization**
   - Confusion matrix, classification report.
   - Feature importance (bar chart).
   - ROC curve and tree visualization.

***

## 💡 Key Insights

- Tree depth and sample split critically affect model performance and overfitting.
- Feature selection and encoding are necessary for robust classification.
- Grid Search CV enables systematic tuning for maximum ROC AUC.
- Visual interpretation of tree structure aids understanding clinical data factors.

***

## 🚀 How to Run

1. **Clone/download** this repository and add `BreastCancer.csv` to the notebook directory.
2. **Install dependencies**:
   ```bash
   pip install pandas numpy scikit-learn matplotlib seaborn
   ```
3. **Open the notebook** in Jupyter or Colab:
   ```bash
   jupyter notebook DecisionTreeGrp_Cancer.ipynb
   ```
4. **Run all cells** to execute preprocessing, training, evaluation, and visualization steps.

***

## 📈 Sample Results

| Metric            | Value (examples)           |
|-------------------|---------------------------|
| Accuracy Score    | ~0.97                      |
| ROC AUC Score     | ~0.98                      |
| Best Parameters   | depth: 4, min_samples_leaf: 15, min_samples_split: 5 |
| Classification Report | Precision, recall, F1 for both classes |
| Visuals           | Tree plot, feature importances, confusion matrix      |

*(Actual figures will depend on the data and parameter choices.)*

***

## 👩‍💻 Author

Sarah S V  
B.Tech – Artificial Intelligence & Data Science  
Rajalakshmi Institute of Technology, Chennai  
📧 [sarahsv.codes@gmail.com](mailto:sarahsv.codes@gmail.com)  
🔗 [LinkedIn Profile](https://www.linkedin.com/in/sarahsv3107/)

***

## 📚 References

- [scikit-learn: Decision Trees](https://scikit-learn.org/stable/modules/tree.html)
- [Matplotlib Documentation](https://matplotlib.org/)
- [Seaborn Documentation](https://seaborn.pydata.org/)
- [UCI Breast Cancer Dataset](https://archive.ics.uci.edu/ml/datasets/breast+cancer+wisconsin+(original))

***
