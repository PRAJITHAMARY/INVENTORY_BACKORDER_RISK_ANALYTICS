<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:242424,50:B8734E,100:242424&height=200&section=header&text=Inventory%20Backorder%20Risk%20Analytics&fontSize=32&fontColor=E7DFD5&animation=fadeIn&fontAlignY=38" width="100%"/>

# Inventory Backorder Risk Analytics

### Predicting Product Backorders Through Machine Learning

<img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=500&size=17&pause=1000&color=B8734E&center=true&vCenter=true&width=650&lines=Turning+Inventory+Data+Into+Insights;Decision+Tree+%7C+Random+Forest+%7C+SVM;A+Comparative+Machine+Learning+Study" />

<br/>

![Python](https://img.shields.io/badge/Python-242424?style=for-the-badge&logo=python&logoColor=E7DFD5)
![Machine Learning](https://img.shields.io/badge/Machine_Learning-B8734E?style=for-the-badge)
![Classification](https://img.shields.io/badge/Binary_Classification-242424?style=for-the-badge)
![Status](https://img.shields.io/badge/Status-Completed-66856D?style=for-the-badge)

</div>

---

## About the Project

Inventory management plays an important role in maintaining product availability and preventing supply chain disruptions.

This project uses machine learning classification algorithms to predict whether a product will go on backorder.

Three algorithms are implemented and compared:

- Decision Tree
- Random Forest
- Support Vector Machine (SVM)

The main objective is to evaluate model performance, compare computational efficiency, and identify a suitable model for further deployment validation.

## Project Objectives

- Analyze product inventory data.
- Perform data cleaning and preprocessing.
- Handle missing values and special-value placeholders.
- Build three machine learning classification models.
- Perform hyperparameter tuning.
- Evaluate models using classification metrics.
- Compare model performance and training time.
- Recommend a suitable model.

## Dataset Information

**Dataset:** Predict Product Backorders  
**Source:** [Kaggle Dataset](https://www.kaggle.com/competitions/clu/data)

| Property | Details |
|---|---|
| Records | 15,243 |
| Columns | 24 |
| Input Features | 21 |
| Target Variable | went_on_backorder |
| Problem Type | Binary Classification |

### Target Distribution

| Class | Records | Percentage |
|---|---:|---:|
| No Backorder (0) | 13,430 | 88.11% |
| Backorder (1) | 1,813 | 11.89% |

The dataset contains an imbalanced target variable. Therefore, precision, recall, and F1 score are important evaluation metrics.

> Note: This is a general product-inventory dataset, not company-specific or motorcycle-dealer-specific data.

## Technology Stack

| Technology | Purpose |
|---|---|
| Python | Programming |
| Pandas | Data manipulation |
| NumPy | Numerical operations |
| Matplotlib | Data visualization |
| Seaborn | Statistical visualization |
| Scikit-learn | Machine learning |
| Google Colab | Development environment |

## Project Workflow

1. Data loading and exploration
2. Data cleaning and missing-value analysis
3. Feature selection
4. Median imputation
5. Stratified train-test split (80:20)
6. Baseline model training
7. Hyperparameter tuning using GridSearchCV
8. Final model evaluation
9. Confusion matrix analysis
10. Model comparison and recommendation

## Machine Learning Models

### 1. Decision Tree

A tree-based classification algorithm that makes predictions using a sequence of decision rules.

### 2. Random Forest

An ensemble learning algorithm that combines multiple decision trees to improve predictive performance.

### 3. Support Vector Machine (SVM)

A supervised learning algorithm that identifies a decision boundary to classify observations.

## Model Performance Comparison

The following results represent the final tuned-model evaluation on the same held-out test dataset.

| Metric | Decision Tree | Random Forest | SVM |
|---|---:|---:|---:|
| Accuracy | 91.64% | **93.67%** | 66.71% |
| Precision | 66.17% | **80.14%** | 20.15% |
| Recall | 60.88% | **62.26%** | 60.61% |
| F1 Score | 0.6341 | **0.7008** | 0.3024 |
| Training Time | **0.067 sec** | 3.268 sec | 10.644 sec |

## Key Findings

- Random Forest achieved the highest accuracy of 93.67%.
- Random Forest obtained the best F1 score of 0.7008.
- Random Forest also achieved the highest precision and recall.
- Decision Tree was the fastest model, with a training time of 0.067 seconds.
- SVM achieved lower precision and F1 score under the selected configuration.
- Accuracy alone is not sufficient for evaluating an imbalanced classification problem.

## Hyperparameter Tuning

| Model | Selected Parameters |
|---|---|
| Decision Tree | max_depth=10, min_samples_split=2 |
| Random Forest | n_estimators=200, max_depth=20 |
| SVM | C=1, kernel=linear, class_weight=balanced |

Hyperparameter tuning was performed using GridSearchCV with 3-fold cross-validation and F1 scoring.

## Visualizations

The project notebook includes:

- Target class distribution
- Missing-value analysis
- Baseline confusion matrices
- Tuned-model confusion matrices
- Model performance comparison
- Training-time comparison

## Deployment Recommendation

**Random Forest is the recommended candidate for further validation** because it achieved the strongest overall predictive performance in this experiment.

Decision Tree is a suitable alternative when model simplicity, interpretability, and fast training are important.

Before real-world deployment, the selected model should be validated using newer operational inventory data. Prediction thresholds should also be evaluated according to the business cost of missed backorders and unnecessary alerts.

## Project Structure

```text
Inventory-Backorder-Risk-Analytics/
│
├── DS6_Inventory_Backorder_Prediction_Organized.ipynb
├── DS6_Final_Model_Comparison.csv
├── README.md
│
└── assets/
    └── screenshots/
        ├── target-distribution.png
        ├── confusion-matrices.png
        ├── model-performance.png
        └── training-time.png
```
<div align="center">

### PROJECT CLOSURE

**Transforming Inventory Data into Meaningful Predictions.**

This project demonstrates a comparative approach to machine learning classification, highlighting the importance of model evaluation, performance optimization, and data-driven decision-making.

<br/>

**Developed as part of the Valentius Kryptix Data Science Internship.**

<br/>

<img src="https://img.shields.io/badge/ANALYZE-242424?style=for-the-badge&labelColor=242424&color=B8734E"/>
<img src="https://img.shields.io/badge/MODEL-B8734E?style=for-the-badge&labelColor=242424"/>
<img src="https://img.shields.io/badge/PREDICT-242424?style=for-the-badge&labelColor=242424&color=66856D"/>

<br/><br/>

*Every dataset tells a story. Every model brings a new perspective.*

<br/>

**THANK YOU FOR EXPLORING THIS PROJECT.**

<br/>

<sub>Python · Machine Learning · Data Science</sub>

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:242424,50:B8734E,100:242424&height=100&section=footer" width="100%"/>

</div>
