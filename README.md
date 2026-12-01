# Breast Cancer Classification

Binary classification of breast tumors (malignant / benign) using logistic
regression on the Wisconsin Diagnostic Breast Cancer dataset (scikit-learn).

## What I did
- Loaded the dataset from scikit-learn (569 samples, 30 numeric features)
- Split the data into train and test sets (80/20, stratified)
- Scaled the features with StandardScaler
- Trained a logistic regression model
- Evaluated it with a confusion matrix, precision, recall and F1-score
- Plotted the model coefficients to see which features matter most

## Results
Accuracy: XX% (replace after re-running the notebook)

## Technologies
Python, pandas, NumPy, scikit-learn, matplotlib

## How to run
Open `breast_cancer_logistic_regression.ipynb` in Google Colab or Jupyter
and run all the cells.

## Note
Educational project, not a medical tool.
