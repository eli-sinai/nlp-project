# Project instructions

- Keep all project implementation code in [Notebook.ipynb](Notebook.ipynb); do not move it into scripts or modules. Keep notebook cells ordered, runnable, and clear about setup, data preparation, training, evaluation, and inference.
- Read [NLP_part_a.pdf](NLP_part_a.pdf) and [NLP_part_b.pdf](NLP_part_b.pdf) before changing the project workflow; follow their deliverables and document any deliberate deviations.
- [data.json](data.json) is JSON Lines (one JSON object per line), not a single JSON array. Load it accordingly, and avoid printing or copying the full dataset into notebook outputs.
- Use `category` as the target and article text fields as inputs. Treat `date`, `authors`, and `link` as metadata, not model features, unless the assignment explicitly motivates their use.
- Verify label counts before mapping categories: the dataset has 42 observed labels, while the assignment describes 41. Document the discrepancy and the rationale for any 6–8-class consolidation; keep the mapping consistent through training, evaluation, and new-article prediction.
- Account for label imbalance and temporal coverage in evaluation. Use reproducible splits and clearly report per-class as well as aggregate metrics; avoid fitting preprocessing or category decisions using held-out test data.
- Keep paths, seeds, and model/training settings configurable near the notebook setup rather than scattered as hardcoded values. Do not invent build or test commands; validate notebook cells in order and state clearly when dependencies or compute are unavailable.
- For new-article classification, reuse the exact training-time text preprocessing, label mapping, and model artifact/configuration. Do not claim a model has been trained or validated unless notebook execution confirms it.
