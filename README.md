# AI for Cybersecurity — PE Malware Classification

Machine learning pipeline that classifies Windows **Portable Executable (PE)** files as *malicious* or *benign* using static features extracted from the binaries, complemented by an **Explainable AI (XAI)** analysis of the trained model.

> Course project — Master's Degree in Cybersecurity, University of Pisa.

## Overview

The goal is to build and evaluate a supervised classifier for static malware detection. Starting from a labelled dataset of PE files (header fields, section metadata, import/export tables, etc.), the project covers the full ML lifecycle: data exploration, preprocessing, model training and evaluation, and finally interpretability of the model's decisions.

Key steps:

- **Goal definition & data acquisition** — framing the binary classification problem (`Benign` as target variable).
- **Data exploration** — distribution analysis, detection of constant/identifier columns (`FileName`, `md5Hash`), correlation analysis (Cramér's V for categorical features, standard correlation for numerical ones).
- **Feature engineering** — handling structurally-zero features (`DebugRVA`, `DebugSize`, `ExportRVA`, `ExportSize`), merging `MajorLinkerVersion`/`MinorLinkerVersion` into a single `LinkerVersion`, dropping low-signal features.
- **Model training & evaluation** — training classifiers on the processed features and assessing performance.
- **Explainability (XAI)** — interpreting the model to understand which features drive predictions.

## Repository structure

```
.
├── DataExploration.ipynb    # Step 0–2: goal definition, data acquisition, EDA, correlation analysis
├── DataProcessing.ipynb     # Step 3: preprocessing and feature engineering
├── XAI.ipynb                # Explainable AI analysis of the trained model
├── Dataset/
│   └── data_file.csv        # Labelled dataset of static PE features
├── Slides.pptx              # Project presentation
└── Slides PDF.pdf           # Presentation (PDF export)
```

## Requirements

The notebooks rely on the standard Python data-science stack:

```shell
pip install pandas numpy scikit-learn matplotlib seaborn jupyter
```

(plus an XAI library such as `shap` / `lime` for `XAI.ipynb`).

## Usage

Run the notebooks in order:

```shell
jupyter notebook
# 1. DataExploration.ipynb
# 2. DataProcessing.ipynb
# 3. XAI.ipynb
```

## Authors

Matteo Giannini · Giacomo Lombardi
