Breast Cancer Prediction Using Machine Learning

A supervised machine learning project that explores the classification of breast tumors as benign or malignant using the Breast Cancer Wisconsin (Diagnostic) Dataset.

The project implements and compares three classification algorithms to evaluate their predictive performance.

Overview

This project demonstrates a complete machine learning workflow, including data exploration, preprocessing, model training, and evaluation.

The main objective is to investigate how different machine learning algorithms perform on a medical classification dataset and compare their results.

Dataset

Breast Cancer Wisconsin (Diagnostic) Dataset

- 569 samples
- 30 numerical features
- 1 target variable: diagnosis
- "M" — Malignant
- "B" — Benign

The dataset was obtained from Kaggle.

Technologies & Libraries

- Python — Programming language
- Pandas & NumPy — Data manipulation and numerical operations
- Matplotlib & Seaborn — Data visualization
- Scikit-learn — Machine learning and model evaluation
- Jupyter Notebook — Development environment

Machine Learning Workflow

1. Exploratory Data Analysis (EDA)

- Examined dataset dimensions and data types.
- Checked for missing values.
- Analyzed statistical summaries.
- Explored diagnosis distribution.
- Visualized class distribution and feature relationships.

2. Data Preprocessing

- Removed unnecessary columns.
- Encoded diagnosis labels into numerical values.
- Split the dataset into training and testing sets (80/20).
- Applied feature scaling using "StandardScaler".

3. Model Training

Three supervised classification algorithms were implemented:

- Logistic Regression
- Decision Tree Classifier
- Random Forest Classifier

4. Model Evaluation

The models were evaluated using accuracy scores and confusion matrices.

Accuracy Comparison

| Model | Accuracy |
|---|---:|
| Logistic Regression | 97.37% |
| Random Forest | 96.49% |
| Decision Tree | 94.74% |

Logistic Regression achieved the highest accuracy among the three implemented models.

Key Findings

- Logistic Regression achieved the best overall accuracy in the experiment.
- Random Forest delivered competitive classification performance.
- Decision Tree achieved a slightly lower accuracy.
- The comparison demonstrates that simpler algorithms can perform very well on structured datasets.

Repository Structure

```text
breast-cancer-prediction/
│
├── docs/
│   ├── project-report.pdf
│   └── project-presentation.pptx
│
├── breast_cancer_prediction.ipynb
├── data.csv
└── README.md
```

Installation & Requirements

Make sure Python is installed, then install the required libraries:

pip install pandas numpy matplotlib seaborn scikit-learn jupyter

Getting Started

1. Clone the repository:

git clone https://github.com/Leia7531/breast-cancer-prediction.git

2. Navigate to the project directory:

cd breast-cancer-prediction

3. Launch Jupyter Notebook:

jupyter notebook

4. Open "breast_cancer_prediction.ipynb" and run the analysis.

Learning Outcomes

- Exploratory data analysis and visualization.
- Data cleaning and preprocessing.
- Feature scaling and dataset splitting.
- Supervised machine learning implementation.
- Model evaluation and performance comparison.
- Working with Python's machine learning ecosystem.

Disclaimer

This project is intended for educational purposes only. It is not a clinically validated diagnostic system and should not be used as a substitute for professional medical evaluation.

---

Developed by: Leia Kanaan


