# Prodigy InfoTech - Data Science Internship  
## Task 3: Decision Tree Classifier on Bank Marketing Dataset

### 📌 Task Description:
Build a Decision Tree Classifier to predict whether a client will subscribe to a term deposit (`yes` or `no`) using the Bank Marketing dataset.

---

### 📁 Dataset Source:
- [Bank Marketing Dataset on UCI](https://archive.ics.uci.edu/ml/datasets/Bank+Marketing)

**Files Used:**
- `bank.csv` (main data)
- `bank-names.txt` (description)
- `bank-full.csv` (complete version)

---

### 🔍 Problem Statement:
Use a Decision Tree to predict the `y` (target variable: subscription yes/no) using client, contact, and campaign attributes.

---

### ⚙️ Tech Stack:
- Python
- Jupyter Notebook
- pandas, numpy, matplotlib, seaborn, scikit-learn

---

### 🧠 Model:
- **Algorithm**: Decision Tree Classifier (from sklearn)
- **Metrics**: Accuracy, Precision, Recall, F1-Score
- **Train-Test Split**: 80-20

---

### 📈 Results:
Achieved reasonable accuracy with balanced precision and recall on test data. Visualized the tree for interpretation.

---

### 📂 Repository Structure:
PRODIGY_DataScience_03/
│
├── bank/ # Raw dataset
│ ├── bank.csv
│ ├── bank-names.txt
│ └── bank-full.csv
│
├── bank-additional/ # Additional dataset
│ ├── bank-additional.csv
│ ├── bank-additional-names.txt
│ └── bank-additional-full.csv
│
├── DecisionTree_BankMarketing.ipynb # Jupyter notebook
├── decision_tree_model.pkl # (Optional) Saved model
└── README.md


---

### ✅ Output:
- Trained model with visualizations
- `submission.csv` (optional for prediction results)
- Saved `.pkl` file

---

### 🧑‍💻 Author:
Arman Teja  
Data Science Intern at Prodigy InfoTech  
July 2025