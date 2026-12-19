# KNN Classifier – Iris Flower Classification

## Project Overview
This project implements a K-Nearest Neighbors (KNN) classifier to classify Iris flowers into three species: Setosa, Versicolor, and Virginica.

## Dataset
- Dataset: Iris Dataset (Scikit-learn built-in dataset)
- Total Records: 150 (149 after removing duplicates)
- Features: 4
- Target Classes: 3

## Technologies Used
- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Jupyter Notebook

## Workflow
1. Loaded the Iris dataset.
2. Performed data exploration and cleaning.
3. Separated features and target.
4. Split data into training and testing sets.
5. Applied StandardScaler for feature scaling.
6. Trained the KNN Classifier.
7. Compared different K values.
8. Applied 5-Fold Cross-Validation.
9. Selected K=11 for the final model.
10. Evaluated the final model.

## Model Configuration
- Algorithm: K-Nearest Neighbors
- Selected K: 11
- Cross-Validation: 5-Fold
- Train-Test Split: 80:20
- Scaling: StandardScaler

## Results
- Cross-Validation Accuracy: 96.67%
- Final Test Accuracy: 100%
- Correct Predictions: 30 out of 30

## Conclusion
The KNN classifier successfully classified all three Iris flower species on the test dataset. Cross-Validation helped select the best K value for the final model.