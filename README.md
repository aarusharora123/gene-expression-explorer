# Gene Expression Explorer

An Educational Python project meant to explore whether unsupervised learning can recover known groups from a synthetically generated gene-expression dataset

## Project Overview

I generated 120 samples with 50 genes. The simulation contains three balanced groups, each with elevated values in a subset of five genes. The remaining 35 genes contain only background variation

Known group labels were excluded from preprocessing


## Tools

Python, JupyterLab, NumPy, pandas, Matplotlib, Seaborn, scikit-learn

## Analysis workflow

1. Generate reproducible synthetic measurements.
2. Check dimensions, missing values, and sample identifiers.
3. Explore distributions with summary statistics, box plots, and a heatmap.
4. Standardize the gene features.
5. Visualize samples using two-component PCA.
6. Compare K-means models with 2–6 clusters using silhouette scores.
7. Evaluate the selected model against the simulated groups.

## Results

| Metric | Result |
|---|---:|
| Selected cluster count | 3 |
| Silhouette score | 0.118 |
| Adjusted Rand index | 1.000 |


## Limitations

This project uses synthetic data with deliberately planted patterns.
It does not establish biological findings or performance on real data.
