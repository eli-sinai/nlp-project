# NLP Course Project

This repository contains an NLP assignment project focused on exploring and preparing a news-article dataset for category classification.

The notebook performs exploratory data analysis, category consolidation using GloVe embeddings, preprocessing, and reproducible train/validation/test preparation.

## Repository contents

- [Notebook.ipynb](Notebook.ipynb) — loads and analyzes the dataset, performs EDA, clusters the 42 original categories into 6–8 groups, and prepares the embeddings.
- [data.json](data.json) — article records in JSON Lines format (one JSON object per line).
- [requirement.txt](requirement.txt) — Python dependencies.

## Dataset and task

The prediction target is `category`. The article-text inputs are `headline` and `short_description`.
`date`, `authors`, and `link` are metadata and are not used as model features.

The dataset contains 42 observed categories. The discrepancy is documented and the notebook compares 6-8 cluster consolidations without determining the final mapping from held-out test data.

## Current embedding approach

- Uses pretrained `glove-wiki-gigaword-300` GloVe embeddings.
- Tokenizes article text with `simple_preprocess`.
- Mean-pools known GloVe vectors to create one 300-dimensional vector per article.
- Builds one mean embedding for each of the 42 original categories.
- Clusters category centroids with deterministic K-Means for 6-8 groups.
- Uses cosine silhouette to evaluate category-centroid separation.
- Uses TruncatedSVD only for 2-dimensional visualization, not for clustering or model features.

## EDA

The notebook explores:

1. Category sample counts and label imbalance.
2. Average and median headline length.
3. Frequent terms in headlines and descriptions after stop-word filtering.
4. Missing values, duplicate records, temporal coverage, and category drift.
5. Combined article-text lengths across categories.

## Preprocessing for classification

The final preprocessing stage:

- Combines `headline` and `short_description` with missing-value handling.
- Normalizes Unicode and HTML entities.
- Removes URLs, emails, markup, extra punctuation, and whitespace.
- Lowercases and tokenizes text, applying EDA and corpus-specific stop words.
- Removes blank, unmapped, and globally duplicate processed texts.
- Maps each original category to the selected 8-cluster GloVe category mapping.
- Creates reproducible 70/15/15 train, validation, and test splits with stratification.
- Mean-pools GloVe vectors for every article in each split.

Reusable variables include:

- `preprocessed_df`, `train_df`, `val_df`, `test_df`
- `train_embeddings`, `validation_embeddings`, `test_embeddings`
- `train_labels`, `validation_labels`, `test_labels`
- `CATEGORY_CLUSTER_MAPS`, `CLUSTER_MEMBERSHIP`, `CATEGORY_MERGE_RESULTS`

## Running the notebook

Open [Notebook.ipynb](Notebook.ipynb) in Jupyter or VS Code and run its cells in order. Ensure Gensim and the other dependencies are available in the selected Python environment and that `data.json` is available at `DATA_PATH`.

The first GloVe clustering run downloads `glove-wiki-gigaword-300` through Gensim (if not already cached locally).
