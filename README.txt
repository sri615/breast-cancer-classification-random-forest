# Breast Cancer Prediction Using Decision Tree and Random Forest

## Project Overview

This project demonstrates the use of Ensemble Learning techniques on the Breast Cancer Wisconsin Dataset using Scikit-learn. The objective is to compare the performance of a single Decision Tree classifier with a Random Forest classifier and analyze feature importance.

The project helps understand:

* Decision Trees
* Random Forests
* Bagging
* Ensemble Learning
* Variance Reduction
* Feature Importance Analysis

---

## Dataset

Dataset: Breast Cancer Wisconsin Diagnostic Dataset

Source:
Scikit-learn built-in dataset (`load_breast_cancer()`)

Dataset Statistics:

* Total Samples: 569
* Total Features: 30
* Classes:

  * Malignant (0)
  * Benign (1)

Features include measurements such as:

* Mean Radius
* Mean Texture
* Mean Area
* Mean Perimeter
* Concavity
* Smoothness
* Symmetry
* Worst Radius
* Worst Area
* Worst Perimeter

---

## Technologies Used

* Python
* Scikit-learn
* Pandas
* Matplotlib

---

## Project Workflow

### 1. Load Dataset

The Breast Cancer dataset is loaded using Scikit-learn.

### 2. Data Splitting

The dataset is divided into:

* Training Set: 80%
* Testing Set: 20%

This allows the model to learn from training data and be evaluated on unseen test data.

### 3. Decision Tree Model

A Decision Tree classifier is trained on the training dataset and evaluated using accuracy.

### 4. Random Forest Model

A Random Forest classifier with 100 trees is trained and evaluated.

Random Forest uses:

* Bootstrap Sampling
* Random Feature Selection
* Majority Voting

to improve performance and reduce overfitting.

### 5. Accuracy Comparison

Both models are compared using accuracy scores.

### 6. Feature Importance Analysis

Random Forest feature importance is used to identify which features contribute most to breast cancer prediction.

---

## Results

Typical results obtained:

| Model         | Accuracy   |
| ------------- | ---------- |
| Decision Tree | ~94% - 95% |
| Random Forest | ~96% - 99% |

Observation:

Random Forest consistently performs better because it combines predictions from multiple decision trees, reducing variance and improving generalization.

---

## Feature Importance

The most influential features are generally:

* Worst Radius
* Worst Perimeter
* Worst Area
* Worst Concave Points
* Mean Concave Points

These features play a major role in distinguishing malignant and benign tumors.

---

## Key Concepts Learned

### Decision Tree

A supervised machine learning algorithm that makes predictions using a tree-like structure of decisions.

### Random Forest

An ensemble learning algorithm that combines multiple decision trees and uses majority voting for classification.

### Bagging

Bagging (Bootstrap Aggregating) creates multiple training datasets using random sampling with replacement and combines predictions from multiple models.

### Variance Reduction

Random Forest reduces model variance by averaging predictions from many trees, making predictions more stable and accurate.

---

## Conclusion

This project successfully demonstrates the advantages of Ensemble Learning using Random Forest over a single Decision Tree.

Key findings:

* Random Forest achieved higher accuracy.
* Ensemble methods reduce overfitting.
* Feature importance helps identify critical predictors.
* Random Forest provides better generalization on unseen data.

Therefore, Random Forest is the preferred model for Breast Cancer classification in this project.
