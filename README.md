# NLP Project

This repository contains an NLP assignment project focused on exploring and preparing a news-article dataset for category classification. The current notebook implements exploratory data analysis (EDA); model training, evaluation, and inference are not yet present in the notebook.

## Repository contents

- [Notebook.ipynb](Notebook.ipynb) — the project's runnable notebook. It loads the data, checks key fields, and investigates category distribution, text characteristics, record quality, and temporal coverage.
- [data.json](data.json) — article records in JSON Lines format (one JSON object per line), not a single JSON array.
- [NLP_part_a.pdf](NLP_part_a.pdf) and [NLP_part_b.pdf](NLP_part_b.pdf) — assignment instructions and deliverables.
- [requirement.txt](requirement.txt) — Python dependencies: NumPy, pandas, PyTorch, Jupyter, and ipykernel.
- [AGENTS.md](AGENTS.md) — project-specific implementation and data-handling guidance.

## Dataset and task

The intended prediction target is `category`. The article text inputs are `headline` and `short_description`. Fields such as `date`, `authors`, and `link` are metadata and should not be used as model features unless the assignment explicitly motivates doing so. The notebook reads the JSON Lines dataset with pandas and expects the data file to be available at `data.json` in the notebook's working directory; update `DATA_PATH` near the notebook setup if needed.

The project guidance notes a label-count discrepancy: the data has 42 observed categories, while the assignment describes 41. Verify and document the discrepancy before making any proposed consolidation to the assignment's 6–8 classes. Keep any selected mapping consistent across training, evaluation, and new-article prediction, and do not determine it from held-out test data.

## Current EDA

The notebook explores these questions before modeling:

1. How many samples are present in each category, and how imbalanced are the labels?
2. What is the average and median headline length overall and by category?
3. Which words are most frequent in headlines and short descriptions after common English stop words are excluded?
4. How complete are the records, how many repeated text pairs are present, and how does category coverage vary over time?
5. How do combined headline and short-description lengths vary across categories?

EDA summaries are intended to inform data preparation and evaluation. Use reproducible splits, account for label imbalance and temporal coverage, and report both per-class and aggregate metrics when modeling is added.

## Running the notebook

Open [Notebook.ipynb](Notebook.ipynb) in Jupyter or VS Code and run its cells in order. Ensure the dependencies listed in [requirement.txt](requirement.txt) are available in the selected Python environment and that `data.json` is at the configured path. The notebook currently loads and analyzes the dataset; it does not yet train or validate a classifier.
