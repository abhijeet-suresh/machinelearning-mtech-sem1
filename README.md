# ML End Sem Project — Matrix-Based Decision Tree Evaluation

**Course:** Machine Learning | MTech Sem 1  
**Roll No:** CB.AI.P2DSC25003  
**Author:** Abhijeet S

---

## Overview

This project implements and benchmarks a **fully matrix-based decision tree evaluator**, based on the paper:

> *"Efficient evolution of decision trees via fully matrix-based fitness evaluation"*

Traditional decision trees evaluate splits using if-else logic, which becomes slow when many candidate trees need to be evaluated (e.g., in evolutionary algorithms). This project replaces that traversal with **pure matrix operations**, enabling:

- All node decisions computed via matrix multiplication
- All samples routed through the tree simultaneously
- Leaf assignments and accuracy computed using linear algebra
- Significant speedup over traditional if-else traversal

> Note: The CRO-DT (Coral Reef Optimization for Decision Trees) component is partially implemented — the RL-based component is excluded.

---

## Notebooks

| Notebook | Description |
|----------|-------------|
| `CB.AI.P2DSC25003.ipynb` | **Main project notebook** — full implementation, experiments, analysis, and conclusions |
| `MLDSC25003.ipynb` | Working/experimental notebook with extended dataset benchmarks |
| `cro_dt.ipynb` | Decision tree with CRO-inspired evolutionary search implementation |

---

## Key Results

Three methods are compared across Iris, Breast Cancer, and Wine Quality datasets:

| Method | Accuracy | Speed |
|--------|----------|-------|
| **Matrix-based (ours)** | Competitive | Fastest (vectorized) |
| Traditional if-else | Same as matrix | Slowest (sequential) |
| Sklearn Decision Tree | Best | Very fast |

The matrix-based method is **orders of magnitude faster** than traditional traversal, making it suitable for evolutionary optimization and large-scale evaluations.

---

## Generated Outputs

- `accuracy_comparison.png` — Train/test accuracy across datasets and methods
- `confusion_matrices.png` — Confusion matrices for all method-dataset pairs
- `speed_comparison.png` — Training and inference time comparison
- `decision_tree_iris.png` / `_breast_cancer.png` / `_wine_quality.png` — Sklearn tree visualizations
- `matrix_tree_results.png`, `matrix_tree_comparison.png`, `matrix_tree_fixed.png` — Matrix method outputs
- `matrix_operations_visual.html` — Interactive visualization of matrix tree operations
- `results_summary.csv` — Summary table of all benchmark metrics

---

## Setup

```bash
pip install numpy pandas matplotlib seaborn scikit-learn
jupyter notebook CB.AI.P2DSC25003.ipynb
```

---

## Reference

Paper: *Efficient evolution of decision trees via fully matrix-based fitness evaluation*
