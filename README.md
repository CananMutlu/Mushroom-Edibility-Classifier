# 🍄 Mushroom Classification with Machine Learning

## 💡 Project Overview
This project presents a comparative analysis of seven different machine learning algorithms to classify mushrooms as either **edible** or **poisonous**. Because mushroom poisoning causes serious health problems due to the visual similarity between toxic and edible species, this study aims to build a highly accurate, automated detection system.

## 📊 Dataset
The models were trained and evaluated on the **Mushroom Classification Dataset** from the UCI Machine Learning Repository.
* **Total Samples:** 8,124
* **Features:** 22 categorical features (e.g., cap shape, odor, gill color)
* **Class Distribution:** 51.8% Edible (4,208) | 48.2% Poisonous (3,916)

## 🤖 Algorithms Evaluated
The following supervised learning models were tested using 10-fold cross-validation:
1. Decision Tree (C4.5 / J48)
2. Random Forest
3. AdaBoost
4. K-Nearest Neighbors (KNN)
5. Support Vector Machine (SVM)
6. Naive Bayes
7. Logistic Regression

## 🚀 Key Findings
* **Top Performance:** Both **AdaBoost** and **Decision Tree (C4.5)** achieved **100% accuracy**.
* **Feature Importance:** The ablation study and feature importance analysis revealed that the **"odor"** feature is the most critical determinant in classifying a mushroom's toxicity, ranking first with an average importance score of 0.57.
* **Comprehensive Metrics:** Models were strictly evaluated not just on accuracy, but also on precision, recall, F1-score, and ROC-AUC to prevent false negatives (classifying a poisonous mushroom as edible).

## 🔧 Technologies & Tools
* **Languages:** Python
* **Libraries:** Scikit-learn, Pandas, NumPy
* **Environment:** Jupyter Notebook / WEKA

## 👩‍💻 Authors
* Canan Mutlu
* Sude Özçoban
* Nurefşan Ceren Doğan
