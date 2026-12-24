# NLP Course Project

This repository contains an NLP assignment project focused on exploring and preparing a news-article dataset for category classification.

The notebook currently performs EDA and exploratory category consolidation.

## Repository contents

- [Notebook.ipynb](Notebook.ipynb) — loads and analyzes the dataset, performs EDA, and explores consolidation of the 42 observed categories into 6-8 groups.
- [requirement.txt](requirement.txt) — Python dependencies.

## Dataset and task

The prediction target is `category`. The article-text inputs are `headline` and `short_description`.
`date`, `authors`, and `link` are metadata and are not used as model features.

The data contains 42 observed categories. This discrepancy is documented and evaluated before category consolidation. The notebook compares 6-8 cluster mappings while keeping the original 42 category labels available for transparent review.

## Recent notebook updates

- Added seaborn, larger plots for clear visualization.
- Added category-level TF-IDF centroid clustering with deterministic K-Means for 6-8 target groups.
- Added exact original-category-to-cluster mappings.
- Added cluster membership, category counts, merged article counts, and centroid silhouette scores.
- Clarified that TruncatedSVD is used only for two-dimensional visualization, not for clustering.

## EDA

The notebook explores:

1. Category sample counts and label imbalance.
2. Average and median headline length.
3. Frequent terms in headlines and descriptions after stop-word filtering.
4. Missing values, duplicate records, and temporal category coverage.
5. Combined article-text lengths across categories.

Any final consolidation mapping should be chosen from the exploratory results, semantic review, cluster balance, and class-imbalance considerations. It must then remain consistent across training, evaluation, and new-article prediction.

## Running the notebook

Open [Notebook.ipynb](Notebook.ipynb) in Jupyter or VS Code and run its cells in order. Ensure the selected Python environment has the required dependencies and that `data.json` is available at `DATA_PATH`.
