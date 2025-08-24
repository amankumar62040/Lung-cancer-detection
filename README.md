# Lung Cancer Detection

This repository contains a machine learning project for **predicting lung cancer** using survey data. The project explores multiple ML models, compares their performance, and evaluates them using appropriate medical metrics.

---

## 📂 Project Structure

```
Lung-cancer-detection/
│
├── Lung Cancer Prediction.ipynb   # Jupyter notebook with full workflow
├── survey lung cancer.csv          # Dataset (not included here)
├── README.md                       # Project documentation
└── requirements.txt                # Python dependencies
```

---

## 📊 Dataset

* **Source:** "survey lung cancer.csv" (medical survey dataset)
* **Target column:** `LUNG_CANCER` (Yes/No)
* **Features:**

  * Gender (M/F → encoded as 1/2)
  * Age
  * Smoking, Alcohol, Shortness of breath, Coughing, and other symptoms

⚠️ Note: The dataset is not included in this repository due to privacy reasons. Please provide your own dataset with similar structure.

---

## 🛠️ Technologies Used

* **Language:** Python 3.9.16
* **Libraries:**

  * `pandas`, `numpy` — data manipulation
  * `matplotlib`, `seaborn` — visualization
  * `scikit-learn` — ML models and evaluation

---

## 🤖 Models Implemented

* Logistic Regression
* K-Nearest Neighbors (KNN)
* Decision Tree
* Random Forest
* Gaussian Naive Bayes
* Support Vector Machine (SVM) (with Bagging & One-vs-Rest)

---

## 📈 Evaluation Metrics

* **Accuracy** — overall correctness
* **Precision** — reliability of positive predictions
* **Recall (Sensitivity)** — ability to detect actual cases (critical in healthcare)
* **F1 Score** — balance between precision & recall
* **Confusion Matrix** — TP, FP, FN, TN counts

👉 For lung cancer detection, **Recall is prioritized** to minimize false negatives.

---

## 🔎 Visualizations

* Correlation heatmap
* Feature distribution histograms
* Confusion matrix heatmaps

---

## 🚀 How to Run

1. Clone the repository:

   ```bash
   git clone https://github.com/your-username/Lung-cancer-detection.git
   cd Lung-cancer-detection
   ```
2. Install dependencies:

   ```bash
   pip install -r requirements.txt
   ```
3. Place the dataset (`survey lung cancer.csv`) in the root folder.
4. Run the Jupyter Notebook:

   ```bash
   jupyter notebook "Lung Cancer Prediction.ipynb"
   ```

---

## 📌 Improvements & Next Steps

* Add **data preprocessing pipelines** (scaling, encoding)
* Use **Stratified train-test split** to handle class imbalance
* Apply **SMOTE oversampling** for minority class
* Perform **hyperparameter tuning** (GridSearchCV)
* Add **ROC-AUC and PR curves**
* Use **SHAP/LIME** for model explainability

---

## ⚠️ Disclaimer

This project is for **educational and research purposes only**. It should **not** be used for clinical decision-making without proper validation and approval by healthcare professionals.

---

## 📜 License

This project is licensed under the MIT License.

---

## 👨‍💻 Author

**Aman Kumar**

* 📧 Email: [amanjdsingh6@gmail.com](mailto:amanjdsingh6@gmail.com)
* 🔗 [LinkedIn](https://www.linkedin.com/in/)

---
