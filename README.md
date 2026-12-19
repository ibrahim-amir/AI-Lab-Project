# Heart Disease Prediction Using Machine Learning

## Group 2

This project focuses on implementing and evaluating five machine learning algorithms using the **UCI Heart Disease Dataset (Cleveland Subset)**. The objective is to analyze patient health attributes, apply data preprocessing techniques, train machine learning models, and compare their performance in predicting the presence of heart disease.

## Group Members

| # | Name | Registration Number |
|---|---|---|
| 1 | Muhammad Ibrahim | L1F24BSCS0869 |
| 2 | Taha Khalid | L1F24BSCS0245 |
| 3 | Noor E Najaf Javed | L1F24BSCS0219 |
| 4 | Noor Fatima | L1F24BSCS0335 |
| 5 | Haseeb Ur Rehman | L1F24BSCS0289 |
| 6 | Muhammad Muhtashim Ali Askari | L1F24BSCS0929 |

## Dataset Information

- **Dataset:** UCI Heart Disease Dataset
- **Subset:** Cleveland
- **Source:** UCI Machine Learning Repository
- **Domain:** Health and Medicine
- **Problem Type:** Classification
- **Total Instances:** 303
- **Number of Input Features:** 13
- **Target Variable:** `num`

**Dataset Link:** https://archive.ics.uci.edu/dataset/45/heart+disease

### Dataset Description

The dataset contains medical information about patients that can be used to analyze and predict the presence of heart disease.

It includes attributes such as:

- Age
- Sex
- Chest Pain Type
- Resting Blood Pressure
- Serum Cholesterol
- Fasting Blood Sugar
- Resting Electrocardiographic Results
- Maximum Heart Rate Achieved
- Exercise-Induced Angina
- ST Depression (Oldpeak)
- Slope
- Number of Major Vessels (CA)
- Thalassemia (Thal)

The original target variable `num` contains values ranging from 0 to 4, representing the absence or presence of heart disease. For binary classification, values 1–4 can be grouped as disease present, while 0 represents no disease.

## Project Objectives

- Understand and explore the selected heart disease dataset.
- Perform necessary data preprocessing and cleaning.
- Implement five machine learning algorithms.
- Train and evaluate the models.
- Generate graphs and visualizations to analyze model performance.
- Compare the results and identify the most suitable model for heart disease prediction.

## Machine Learning Algorithms

The following five machine learning algorithms are implemented:

| # | Algorithm | Learning Type |
|---|---|---|
| 1 | Naive Bayes | Supervised |
| 2 | K-Nearest Neighbors (KNN) | Supervised |
| 3 | K-Means Clustering | Unsupervised |
| 4 | Decision Tree | Supervised |
| 5 | Random Forest | Supervised |

Random Forest is selected instead of Linear Regression because the project focuses on a classification problem.

## Project Workflow

### 1. Data Preprocessing

The dataset undergoes the necessary preprocessing steps to prepare it for machine learning.

The preprocessing techniques include:

- Handling missing values.
- Removing duplicate records.
- Encoding categorical variables.
- Feature scaling and normalization.
- Detecting and handling outliers.
- Feature selection.
- Splitting the dataset into training and testing sets.

*Note: Preprocessing techniques are applied wherever applicable.*

### 2. Model Training and Implementation

All five machine learning algorithms are implemented and trained using the preprocessed dataset.

Each algorithm is evaluated according to its learning approach and suitability for the heart disease prediction task.

### 3. Results and Visualization

Relevant graphs and visualizations are generated to evaluate and compare the performance of the implemented models.

The project includes the following visualizations wherever applicable:

1. Confusion Matrix
2. ROC Curve
3. Accuracy Comparison
4. Precision Comparison
5. Recall Comparison
6. F1-Score Comparison
7. Feature Importance Graph
8. Correlation Heatmap
9. Learning Curves
10. Actual vs. Predicted Values Plot

### 4. Model Comparison

The performance of the implemented algorithms is compared using appropriate evaluation metrics.

The comparison focuses on:

- Overall model performance.
- Classification accuracy.
- Precision and recall.
- F1-score.
- Strengths and limitations of each algorithm.
- Identification of the most suitable model.

## Evaluation Metrics

| Metric | Description |
|---|---|
| Accuracy | Measures the proportion of correct predictions. |
| Precision | Measures how many positive predictions are actually positive. |
| Recall | Measures how many actual positive cases are correctly identified. |
| F1-Score | Harmonic mean of precision and recall. |
| Confusion Matrix | Displays correct and incorrect classification predictions. |
| ROC-AUC | Measures classification performance across different thresholds. |

For K-Means clustering, appropriate clustering evaluation metrics such as Silhouette Score and Davies-Bouldin Index are considered where applicable.

## Technologies and Libraries

The project uses Python and the following libraries:

- **Python** – Programming language.
- **Pandas** – Data manipulation and analysis.
- **NumPy** – Numerical computations.
- **Scikit-learn** – Machine learning algorithms and evaluation.
- **Matplotlib** – Data visualization.
- **Seaborn** – Statistical data visualization.
- **Jupyter Notebook / Google Colab** – Development environment.

## Project Structure

```text
Heart-Disease-Prediction/
│
├── dataset/
│   └── heart_disease.csv
│
├── notebooks/
│   └── heart_disease_prediction.ipynb
│
├── visualizations/
│   ├── confusion_matrices/
│   ├── roc_curves/
│   ├── model_comparisons/
│   ├── feature_importance/
│   └── other_visualizations/
│
├── README.md
└── requirements.txt
```

*The directory structure may vary depending on the final implementation.*

## Installation and Setup

### 1. Clone the Repository

```bash
git clone <repository-url>
```

### 2. Navigate to the Project Directory

```bash
cd Heart-Disease-Prediction
```

### 3. Install Dependencies

```bash
pip install -r requirements.txt
```

### 4. Run the Project

Open the Jupyter Notebook or Google Colab notebook and execute the cells sequentially.

## Results

The following table will be used to compare the performance of the implemented models.

| Algorithm | Accuracy | Precision | Recall | F1-Score |
|---|---|---|---|---|
| Naive Bayes | TBD | TBD | TBD | TBD |
| KNN | TBD | TBD | TBD | TBD |
| K-Means | N/A* | N/A* | N/A* | N/A* |
| Decision Tree | TBD | TBD | TBD | TBD |
| Random Forest | TBD | TBD | TBD | TBD |

*K-Means is an unsupervised algorithm; classification metrics are not directly applicable unless its cluster assignments are evaluated against the actual labels.*

## Conclusion

This project demonstrates the application of machine learning techniques to the UCI Heart Disease Dataset (Cleveland Subset).

By implementing and evaluating five different algorithms, the project aims to understand how different machine learning approaches perform on medical classification and clustering tasks.

The final comparison will help identify the strengths, limitations, and overall suitability of each implemented algorithm for predicting the presence of heart disease.

---

**Course:** Artificial Intelligence 
**Project:** Heart Disease Prediction Using Machine Learning  
**Group:** 2  
**Dataset Source:** UCI Machine Learning Repository

**Dataset Citation:**
Janosi, A., Steinbrunn, W., Pfisterer, H., & Detrano, R. (1989). Heart Disease. UCI Machine Learning Repository. https://doi.org/10.24432/C52P4X