# D2: Tumour Classification: Gini vs Entropy

**Course:** Statistics for Data Science (B.Tech), Shoolini University
**Student:** Vinayak Pant
**Reg. ID:** GF202455018
**Topic:** Decision Tree (Practical Examination, Question D2)

## Problem

A diagnostic centre wants a tree-based screening tool that misses as few malignant tumours as possible. This project compares two decision trees (`criterion='gini'` and `criterion='entropy'`, both `max_depth=4`) on the Breast Cancer Wisconsin dataset.

- Dataset: `sklearn.datasets.load_breast_cancer()` (target 0 = malignant, 1 = benign)
- Split: 75/25 with `random_state=0` and `stratify=y` (426 train, 143 test; 53 malignant and 90 benign in test)

## What the notebook does

1. Trains a Gini tree and an entropy tree (`max_depth=4`).
2. Prints accuracy, confusion matrix and classification report for each.
3. Computes malignant-class recall separately for both trees.
4. Plots the top 5 feature importances of the better tree.
5. Answers the two follow-up questions in markdown cells.

## Results

| Metric | Gini | Entropy |
|---|---|---|
| Accuracy | 0.9091 | 0.9301 |
| Confusion matrix | [[49, 4], [9, 81]] | [[50, 3], [7, 83]] |
| Malignant recall | 0.9245 | 0.9434 |
| Malignant tumours missed (FN) | 4 | 3 |

The entropy tree is better: higher malignant recall and one fewer missed cancer. In its top 5 features, `worst perimeter` dominates (importance 0.66), followed by `mean concave points`, `worst concave points`, `worst texture` and `worst radius`.

## Files

- `D2_Vinayak_Pant_GF202455018.ipynb`: notebook with code and all outputs
- `README.md`: this file

## How to run

1. Open the notebook in Google Colab or Jupyter (Python 3).
2. Make sure `numpy`, `pandas`, `scikit-learn` and `matplotlib` are installed (all are preinstalled in Colab).
3. Run all cells from top to bottom. No external data is needed because the dataset ships with scikit-learn.

## Note

An LLM (Claude) was used to help write the code and explanations. The prompt used is included in the submitted report.
