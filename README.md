Breast Cancer Prediction



A machine learning classification project that explores the use of supervised learning algorithms to distinguish between benign and malignant breast tumors using the Breast Cancer Wisconsin (Diagnostic) dataset.



Overview



This project applies data analysis and machine learning techniques to a breast cancer dataset, comparing different classification models to evaluate their ability to identify tumor diagnoses based on numerical features.



The main objective is to explore the machine learning workflow, from data preparation and exploratory analysis to model training and performance evaluation.



Dataset



The project uses the Breast Cancer Wisconsin (Diagnostic) Dataset, which contains:



\- 569 samples.

\- 30 numerical features describing cell nuclei characteristics.

\- A binary diagnosis target:

&#x20; - "M" — Malignant

&#x20; - "B" — Benign



The dataset was obtained from Kaggle.



Technologies \& Tools



\- Python — Main programming language

\- Pandas \& NumPy — Data manipulation and numerical operations

\- Matplotlib \& Seaborn — Data visualization

\- Scikit-learn — Data preprocessing, model training, and evaluation

\- Jupyter Notebook — Development and experimentation



Machine Learning Workflow



1\. Exploratory Data Analysis



\- Inspected dataset dimensions, data types, and statistical summaries.

\- Checked for missing values.

\- Analyzed the distribution of diagnosis classes.

\- Created visualizations to better understand the dataset.



2\. Data Preprocessing



\- Removed unnecessary columns, including the ID and empty columns.

\- Encoded diagnosis labels into numerical values.

\- Split the dataset into training and testing sets (80/20).

\- Standardized numerical features using "StandardScaler".



3\. Model Training



Three supervised machine learning classification algorithms were implemented and compared:



Algorithm| Description

Logistic Regression| Linear classification model

Decision Tree| Tree-based classification model

Random Forest| Ensemble learning method



4\. Model Evaluation



Model performance was examined using:



\- Accuracy scores.

\- Confusion matrices.

\- Comparative visualizations.



These evaluation methods helped assess and compare the classification performance of the implemented models.



Repository Structure



breast-cancer-prediction/

├── breast\_cancer\_prediction.ipynb

├── data.csv

├── docs/

│   ├── project-report.pdf

│   └── presentation.pptx

└── README.md



Key Learning Outcomes



\- Exploratory data analysis and data visualization.

\- Data cleaning and preprocessing.

\- Feature scaling and dataset splitting.

\- Implementation of supervised machine learning algorithms.

\- Model evaluation and performance comparison.

\- Working with Python's machine learning ecosystem.



Disclaimer



This project is intended for educational and research purposes only. It is not a clinically validated diagnostic system and should not be used as a substitute for professional medical evaluation.



\---





