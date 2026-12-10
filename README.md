# Phishing-URL-Detection
Machine Learning Based Phishing URL Detection
# Phishing Website Detection Using Machine Learning

## 📌 Project Overview

Phishing is a common cybersecurity threat in which attackers create fraudulent websites that imitate legitimate websites to steal sensitive information such as usernames, passwords, banking credentials, and personal details.

This project implements a **machine-learning-based phishing website detection system** using the UCI Phishing Websites dataset. It uses two ensemble-learning algorithms:

- Random Forest (RF)
- Extreme Gradient Boosting (XGBoost)

The optimized models are combined using an **equal-weight Soft Voting Classifier** to classify websites as legitimate or phishing.

The implementation emphasizes dataset cleaning, duplicate and conflicting-label analysis, leakage-aware preprocessing, hyperparameter optimization, and independent test evaluation.

## 🎯 Project Objectives

- Detect phishing and legitimate websites using machine-learning techniques.
- Analyze duplicate feature vectors and conflicting target labels.
- Apply appropriate data preprocessing techniques.
- Optimize Random Forest and XGBoost using RandomizedSearchCV.
- Combine optimized classifiers through soft voting.
- Evaluate performance using accuracy, precision, recall, F1-score, and PR-AUC.

## 📂 Dataset Information

**Dataset:** UCI Phishing Websites Dataset

**Source:** [UCI Machine Learning Repository](https://archive.ics.uci.edu/dataset/327/phishing+websites)

| Dataset property | Details |
|---|---|
| Original records | 11,055 |
| Input features | 30 |
| Target classes | 2 |
| Cleaned records | 5,721 |
| Removed records | 5,334 |
| Remaining duplicate records | 0 |

### Target Classes

- `0` – Legitimate Website
- `1` – Phishing Website

## ⚙️ Methodology

The project follows these major implementation steps:

### 1. Dataset Loading

The UCI Phishing Websites dataset is loaded and inspected to understand its structure, features, target labels, and data quality.

### 2. Dataset Cleaning

Duplicate feature vectors and feature groups associated with conflicting target labels are examined.

- Identical feature vectors with conflicting labels are removed.
- One representative record is retained from duplicate groups with consistent labels.
- The cleaned dataset contains 5,721 records.

### 3. Data Partitioning

The cleaned dataset is divided using stratified sampling:

| Subset | Percentage |
|---|---:|
| Training | 70% |
| Validation | 10% |
| Independent Testing | 20% |

The independent test set contains 1,145 records.

### 4. Data Preprocessing

Preprocessing is integrated into the machine-learning pipeline.

- Median imputation for numerical attributes.
- Most-frequent-value imputation for categorical attributes, if present.
- One-hot encoding for categorical attributes, if present.
- Preprocessing transformations are fitted using training data to reduce information leakage.

### 5. Random Forest Classifier

Random Forest is used to construct multiple decision trees and combine their predictions for classification.

### 6. XGBoost Classifier

XGBoost uses gradient boosting to build an ensemble of decision trees and improve classification performance.

### 7. Hyperparameter Optimization

Both classifiers are optimized independently using `RandomizedSearchCV`.

- Search iterations: 20 configurations per classifier.
- Cross-validation: 5-fold StratifiedKFold.
- Optimization metric: F1-score.

### 8. Soft Voting Ensemble

The optimized Random Forest and XGBoost models are combined using an equal-weight soft-voting strategy.

The final prediction is based on the average predicted class probabilities:

\[
P_{\text{ensemble}} =
\frac{P_{\text{RF}} + P_{\text{XGBoost}}}{2}
\]

The class with the highest averaged probability is selected as the final prediction.

## 🏗️ Project Architecture

```text
UCI Phishing Websites Dataset
             |
             v
     Dataset Inspection
             |
             v
 Duplicate and Conflicting-
      Label Analysis
             |
             v
    Stratified Splitting
             |
             v
   Data Preprocessing
             |
       +-----+-----+
       |           |
       v           v
  Random Forest   XGBoost
       |           |
       v           v
 Hyperparameter Optimization
       |           |
       +-----+-----+
             |
             v
     Equal-Weight Soft Voting
             |
             v
    Independent Test Evaluation
             |
             v
     Performance Analysis
```

## 📊 Experimental Results

The final RF-XGBoost soft-voting ensemble was evaluated on an independent test set containing 1,145 records.

### Overall Performance

| Evaluation Metric | Result |
|---|---:|
| Accuracy | **96.77%** |
| Phishing Precision | **98.26%** |
| Phishing Recall | **95.43%** |
| Phishing F1-Score | **96.82%** |
| PR-AUC | **0.9961** |

### Classification Report

| Class | Precision | Recall | F1-Score | Support |
|---|---:|---:|---:|---:|
| Legitimate | 0.9527 | 0.9819 | 0.9671 | 554 |
| Phishing | 0.9826 | 0.9543 | 0.9682 | 591 |
| Macro Average | 0.9676 | 0.9681 | 0.9677 | 1,145 |
| Weighted Average | 0.9681 | 0.9677 | 0.9677 | 1,145 |

### Confusion Matrix

| Actual / Predicted | Legitimate | Phishing |
|---|---:|---:|
| Legitimate | 544 | 10 |
| Phishing | 27 | 564 |

The model correctly classified 544 legitimate websites and 564 phishing websites.

## 🛠️ Technologies Used

- **Programming Language:** Python
- **Data Processing:** Pandas, NumPy
- **Machine Learning:** Scikit-learn
- **Classification Algorithms:** Random Forest, XGBoost
- **Model Optimization:** RandomizedSearchCV
- **Evaluation:** Scikit-learn Metrics
- **Visualization:** Matplotlib, Seaborn
- **Development Environment:** Jupyter Notebook / Google Colab

## 📦 Installation

Clone the repository:

```bash
git clone https://github.com/YOUR-USERNAME/YOUR-REPOSITORY.git
```

Navigate to the project directory:

```bash
cd YOUR-REPOSITORY
```

Install the required Python libraries:

```bash
pip install numpy pandas scikit-learn xgboost matplotlib seaborn
```

## ▶️ Running the Project

1. Clone or download this repository.
2. Download the UCI Phishing Websites dataset.
3. Place the dataset in the appropriate project directory.
4. Open the implementation notebook or Python script.
5. Execute the cells or script in the specified order.
6. Review the model training, optimization, and evaluation results.

**Note:** Update the dataset path and execution commands according to the actual filenames in your repository.

## 📈 Evaluation Metrics

The implementation uses the following evaluation metrics:

- **Accuracy:** Measures the overall proportion of correctly classified websites.
- **Precision:** Measures how many predicted phishing websites are actually phishing websites.
- **Recall:** Measures how many actual phishing websites are correctly detected.
- **F1-Score:** Harmonic mean of precision and recall.
- **PR-AUC:** Measures the area under the precision-recall curve.

## 🔮 Future Improvements

- Evaluate the model using additional phishing website datasets.
- Test performance on newly collected and time-separated website data.
- Improve phishing detection recall and reduce false negatives.
- Investigate lightweight machine-learning models for real-time deployment.
- Develop a web-based interface for phishing website classification.

