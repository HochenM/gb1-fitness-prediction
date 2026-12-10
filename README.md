
# GB1 Protein Fitness Prediction

**CS512 – Machine Learning | Sabancı University**

## Project Overview

This project aims to predict the experimentally measured
fitness of GB1 protein variants using machine learning.

We investigate how different protein feature representations,
including sequence-based encoding, biochemical descriptors,
and pretrained protein language model embeddings,
affect predictive performance across different
machine learning algorithms.

## Dataset

We use the **GB1 dataset** from the Fitness Landscape
Inference for Proteins (FLIP) benchmark, containing
8,733 protein variants with experimentally measured
fitness scores.

- Sequence length: 265 amino acids
- Variable positions: 39, 40, 41, and 54
- Wild-type representation: VDGV
- Learning task: Supervised regression

The original FLIP sampled split is preserved:

| Partition | Samples | Percentage |
|---|---:|---:|
| Training | 6,289 | 72% |
| Validation | 699 | 8% |
| Testing | 1,745 | 20% |
| Total | 8,733 | 100% |

## Feature Representations

Three feature representations have been generated
and validated.

| Dataset | Representation | Features |
|---|---|---:|
| A | One-Hot Encoding | 80 |
| B | One-Hot + Biochemical Descriptors | 93 |
| C | ESM-2 Embeddings | 320 |

### Dataset A — Sequence Only

One-hot encoding of the four variable amino acid
positions using the 20 standard amino acids.

### Dataset B — Sequence + Biochemical

One-hot encoding combined with 13 additional descriptors:

- Kyte–Doolittle hydrophobicity (4)
- Approximate side-chain charge (4)
- Amino acid volume (4)
- Mutation count relative to the wild type (1)

### Dataset C — Protein Language Model Embeddings

Contextual protein embeddings extracted using the
pretrained ESM-2 model.

- Model: `esm2_t6_8M_UR50D`
- Parameters: Approximately 8 million
- Representation: Final Transformer layer
- Pooling: Mean pooling across amino acid residues
- Embedding dimension: 320
- Fine-tuning: None (frozen feature extraction)

## Processed Datasets

| File | Samples | Input Features |
|---|---:|---:|
| `sequence_only.csv` | 8,733 | 80 |
| `sequence_biochemical.csv` | 8,733 | 93 |
| `esm_embeddings.csv` | 8,733 | 320 |

All three datasets contain identical experimental
fitness targets and predefined partition assignments.

All features are provided **without scaling**.

- `target`: Experimental fitness score.
- `split`: Training, validation, or testing assignment.

Neither `target` nor `split` should be included
as an input feature.

## Machine Learning Models

- Ridge Regression
- XGBoost Regressor
- Neural Network (NN)

Each model will be evaluated using all three feature
representations, resulting in nine experimental
configurations.

## Training Protocol

- Preserve the original training, validation, and
  testing partitions.
- Use validation data for hyperparameter selection.
- Apply feature standardization for Ridge Regression
  and Neural Networks where appropriate.
- Fit scaling transformations exclusively on training data.
- XGBoost does not require feature scaling.
- Reserve testing data for final performance evaluation.

## Evaluation Metrics

- Mean Absolute Error (MAE)
- Root Mean Squared Error (RMSE)
- Coefficient of Determination (R²)
- Spearman Rank Correlation

## Project Status

- [x] Data exploration and quality assessment
- [x] Data preprocessing
- [x] One-hot encoding
- [x] Biochemical feature engineering
- [x] ESM-2 embedding extraction
- [x] Dataset validation and export
- [ ] Model training
- [ ] Hyperparameter optimization
- [ ] Performance evaluation and comparison
- [ ] Progress report and presentation
- [ ] Final report and presentation

## Tools and Libraries

Python, Pandas, NumPy, Scikit-learn, Matplotlib,
PyTorch, XGBoost, and ESM.

## References

- [FLIP Benchmark](https://github.com/J-SNACKKB/FLIP)
- [Original GB1 Study — Wu et al. (2016)](https://doi.org/10.7554/eLife.16965)
- [ESM — Protein Language Models](https://github.com/facebookresearch/esm)

## Team Members

- Hossein Moein
- Merve Kaftan
- Özge Nur Öztürk

---

CS512 – Machine Learning  
Sabancı University | Fall 2026–2027
