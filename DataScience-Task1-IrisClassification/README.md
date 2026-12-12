# Iris Flower Classification

**Internship:** Oasis Infobyte (OIBSIP) | **Track:** Data Science | **Task 1**
**Author:** Tammana Bala Meghana

## Objective
Classify iris flowers into Setosa, Versicolor or Virginica using their measurements.

## Tools
Python, pandas, matplotlib, seaborn, scikit-learn, Jupyter Notebook

## Steps
1. Loaded the Iris dataset from scikit-learn
2. EDA: shape, data types, null check, statistics
3. Visualisations: pairplot, box plots, correlation heatmap
4. Feature discussion: petal length and petal width are most important
5. 80/20 train/test split (stratified)
6. Trained Logistic Regression, KNN and Random Forest
7. Evaluated with accuracy, confusion matrix and classification report
8. Selected the best model

## Results
| Model | Accuracy |
|---|---|
| K-Nearest Neighbours | 1.0000 |
| Logistic Regression | 0.9667 |
| Random Forest | 0.9000 |

**Best model:** K-Nearest Neighbours. The test set is small (30 samples), so the differences between models are small.

## Files
- `iris_classification.ipynb`: full code and notes
- `screenshots/`: output screenshots

## How to run
pip install numpy pandas matplotlib seaborn scikit-learn jupyter
jupyter notebook iris_classification.ipynb
