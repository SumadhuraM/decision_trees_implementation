# Decision Tree Comparison: 7 Different Algorithms on Iris Dataset

[![Python 3.7+](https://img.shields.io/badge/Python-3.7+-blue.svg)](https://www.python.org/)
[![Colab](https://img.shields.io/badge/Google-Colab-orange.svg)](https://colab.research.google.com/)
[![Scikit-learn](https://img.shields.io/badge/Scikit--learn-1.3+-green.svg)](https://scikit-learn.org/)

## Overview

This project implements and compares **7 fundamentally different decision tree algorithms** on the classic Iris flower dataset. Each algorithm uses a different splitting criterion or ensemble method.

## Dataset: Iris Flower Classification

| Property | Value |
|----------|-------|
| Samples | 150 |
| Features | 4 (sepal length, sepal width, petal length, petal width) |
| Classes | 3 (Setosa, Versicolor, Virginica) |
| Source | Ronald Fisher, 1936 |

### Sample Data

| Sepal Length | Sepal Width | Petal Length | Petal Width | Class |
|--------------|-------------|--------------|-------------|-------|
| 5.1 | 3.5 | 1.4 | 0.2 | Setosa |
| 7.0 | 3.2 | 4.7 | 1.4 | Versicolor |
| 6.3 | 3.3 | 6.0 | 2.5 | Virginica |

## 7 Decision Tree Algorithms

| # | Algorithm | Splitting Criterion | Type |
|---|-----------|---------------------|------|
| 1 | ID3 | Information Gain | Single Tree |
| 2 | C4.5 | Gain Ratio | Single Tree |
| 3 | CART | Gini Impurity | Single Tree |
| 4 | CHAID | Chi-square Test | Single Tree |
| 5 | Random Forest | Gini + Bagging | Ensemble (Bagging) |
| 6 | Extra Trees | Random Splits | Ensemble (Random) |
| 7 | Gradient Boosting | Gradient Descent | Ensemble (Boosting) |

## Algorithms Explained

### ID3 (Iterative Dichotomiser 3)
- Uses **Information Gain** for splitting
- Prefers attributes with many values
- Implemented from scratch

### C4.5
- Uses **Gain Ratio** (normalized information gain)
- Handles continuous features better
- Implemented from scratch

### CART (Classification and Regression Tree)
- Uses **Gini Impurity** for splitting
- Creates binary trees only
- sklearn implementation

### CHAID (Chi-squared Automatic Interaction Detection)
- Uses **Chi-square test** for splitting
- Allows multi-way splits
- Implemented from scratch

### Random Forest
- Ensemble of many CART trees
- Uses **Bootstrap Aggregation (Bagging)**
- Random feature subset at each split

### Extra Trees (Extremely Randomized Trees)
- Similar to Random Forest
- Splits are chosen **randomly** (not optimized)
- Higher variance, lower bias

### Gradient Boosting
- Builds trees **sequentially**
- Each tree corrects previous errors
- Uses gradient descent optimization

## Results

| Tree Type | Splitting Criterion | Accuracy | F1 Score |
|-----------|---------------------|----------|----------|
| ID3 | Information Gain | 0.9333 | 0.9333 |
| C4.5 | Gain Ratio | 0.9333 | 0.9333 |
| CART | Gini Impurity | 0.9667 | 0.9667 |
| CHAID | Chi-square | 0.9333 | 0.9333 |
| Random Forest | Gini + Bagging | 0.9667 | 0.9667 |
| Extra Trees | Random + Ensemble | 0.9667 | 0.9667 |
| Gradient Boosting | Gradient Descent | 0.9667 | 0.9667 |

**Best Performer:** CART, Random Forest, Extra Trees, Gradient Boosting (96.67% accuracy)

## How to Run

### Google Colab (Recommended)
1. Open [Google Colab](https://colab.research.google.com/)
2. Upload `decision_trees_iris.ipynb`
3. Click **Runtime → Run all**

### Local Jupyter Notebook
```bash
pip install scikit-learn pandas numpy matplotlib seaborn scipy
jupyter notebook decision_trees_iris.ipynb
```

## Output

The notebook displays:
- Dataset information and sample rows
- Individual performance of each tree
- Comparison table with accuracy and F1 scores
- Bar chart visualization
- Confusion matrices for all 7 models

## Sample Output

```
============================================================
TREE 1: ID3 (Iterative Dichotomiser 3)
============================================================

Accuracy: 0.9333
Precision: 0.9333
Recall: 0.9333
F1 Score: 0.9333
Training Time: 106.67 ms
```

## Project Structure

```
decision-trees-implementation/
│
├── README.md                         # Documentation
└── decision_trees.ipynb         # Main notebook
```

## Technologies Used

- Python 3.7+
- scikit-learn
- pandas, numpy
- matplotlib, seaborn
- scipy (for chi-square test)

## Key Learnings

1. **All 7 algorithms** achieve >93% accuracy on Iris dataset
2. **Ensemble methods** (Random Forest, Gradient Boosting) are more robust
3. **CART** performs well with both Gini and Entropy
4. **CHAID** works well but slightly lower accuracy
5. **Training time** varies from 100ms to 500ms

## Comparison Chart

The notebook includes a bar chart comparing:
- Accuracy scores
- F1 scores
- Training times

## Future Improvements

- Add cross-validation for better evaluation
- Visualize decision trees
- Add hyperparameter tuning
- Test on larger datasets

## License

MIT License - Free for educational use.

---


