<h1 align="center">Machine Learning for Automated Essay Scoring</h1>

<p align="center">Linguistic feature engineering, regression model training and evaluation for Portuguese-language educational texts.</p>

<p align="center">
  <img src="https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white" alt="Python">
  <img src="https://img.shields.io/badge/scikit--learn-1.5.2-F7931E?logo=scikitlearn&logoColor=white" alt="scikit-learn">
  <img src="https://img.shields.io/badge/spaCy-3.8.2-09A3D5?logo=spacy&logoColor=white" alt="spaCy">
  <img src="https://img.shields.io/badge/Research-PIBIC%2FCNPq-345995" alt="PIBIC/CNPq">
</p>

## Project overview

This repository contains the experimental machine learning component of an undergraduate research project on automated assessment of school essays written in Portuguese. The research was conducted at the State University of Mato Grosso do Sul (UEMS) under the PIBIC/CNPq undergraduate research program (2024–2025).

The objective was to investigate whether linguistic features extracted from essays can be used to estimate human-assigned scores through supervised regression. The project covers corpus preparation, feature extraction, model training, performance evaluation and serialization of trained models for integration into a software application.

The companion [Automated Essay Scoring web application](https://github.com/GuiBarao/Avaliacao-Automatica-de-Textos) provides a Django-based interface for submitting essays, selecting assessment criteria and educational corpora, and consulting assessment history.

## Research scope

- Two educational corpora: a Kaggle corpus of school essays and the [UOL essay corpus](https://github.com/gpassero/uol-redacoes-xml), associated with secondary-school/ENEM-style writing.
- Nine groups of linguistic features and one combined feature set.
- Twenty serialized models in the main `modelos_treinados/` directory: ten per corpus.
- Random Forest regression as the main training approach, with additional Gradient Boosting experiments maintained separately.
- Comparison of predicted scores with human-assigned scores using regression and agreement metrics.

## Processing pipeline

```mermaid
flowchart TD
    A[Educational essay corpora] --> B[Corpus preparation and score normalization]
    B --> C[XML corpora]
    C --> D[Linguistic feature extraction]
    D --> E[Feature CSV files]
    E --> F[Train-test split]
    F --> G[Regression model training]
    G --> H[Serialized models]
    F --> I[Held-out features and human scores]
    H --> J[Prediction and evaluation]
    I --> J
    J --> K[Metrics, spreadsheets and charts]
    H --> L[Django companion application]
```

## Linguistic feature engineering

The feature extraction code uses spaCy's Portuguese language pipeline, lexical statistics, readability formulas and numerical representations of text. Examples of the implemented feature groups are listed below.

| Feature group | Examples of extracted signals |
| --- | --- |
| Lexical sophistication | Word and sentence lengths, vocabulary counts and stopword counts |
| Readability | Gunning Fog, Flesch Reading Ease, Flesch–Kincaid and other readability measures |
| Lexical diversity | Type-token statistics, Guiraud's index and Yule's K |
| Grammar | Part-of-speech diversity and syntactic tree depth |
| Part-of-speech tags | Counts of grammatical categories |
| Mechanics | Spelling and capitalization indicators |
| Coherence | Cosine and Euclidean distances between text representations |
| Spatial data | Centroid and distance-matrix statistics |
| Spatial autocorrelation | Moran's I, Getis' G and Geary's C |
| General | Combined feature vector from the nine groups |

The features serve as inputs to models trained against overall human-assigned scores. Feature-specific models should not be interpreted as independently validated human rubric subscores.

## Model training

The main training code in [`main.py`](main.py) uses a 75% training / 25% test split with `random_state=62` and separates the last CSV column (the assessment score) from the feature columns.

The Random Forest configuration implemented in the training code is:

| Parameter | Value |
| --- | --- |
| `n_estimators` | 200 |
| `max_depth` | 10 |
| `min_samples_split` | 5 |
| `min_samples_leaf` | 2 |
| `max_features` | `sqrt` |
| `bootstrap` | `True` |
| `random_state` | 317 (default experiment) |

The repository also includes repeated training experiments with different seeds in `treinamentos/treina.py` and experimental Gradient Boosting models. The original corpus split labels and the later feature-level train-test split are separate stages of the code; the latter is the split used by the main training function.

## Evaluation

The analysis scripts compare predictions against human-assigned scores using the following metrics:

| Metric | Purpose |
| --- | --- |
| MAE | Mean absolute prediction error |
| MSE | Mean squared prediction error |
| RMSE | Root mean squared prediction error |
| R² | Coefficient of determination |
| Quadratic weighted kappa | Agreement between discrete human and predicted scores |

Existing experimental outputs are available in [`analise/planilhas/`](analise/planilhas/), [`analise/graficos/`](analise/graficos/) and [`analise/pdfs/`](analise/pdfs/). These include corpus-specific spreadsheets and visual comparisons of human and system scores. The numerical results are not reproduced here because the underlying reports have not been revalidated for this documentation.

## Technology stack

| Technology | Purpose |
| --- | --- |
| Python | Research and model training |
| scikit-learn 1.5.2 | Regression, splitting and evaluation |
| spaCy 3.8.2 / `pt_core_news_lg` 3.8.0 | Portuguese natural language processing |
| NumPy 2.0.2 / pandas 2.2.3 | Feature matrices and data processing |
| SciPy 1.14.1 | Numerical and distance calculations |
| Matplotlib 3.10.3 | Experimental visualizations |
| joblib | Model serialization and loading |
| openpyxl 3.1.5 | Excel-based experiment reports |

## Project structure

```text
Machine-Learning-para-AAT/
├── main.py                     # Training functions and experimental entry point
├── requirements.txt            # Pinned dependencies
├── src/
│   ├── Texto.py                # Text representation and linguistic features
│   └── Modelo.py               # Corpus-level feature extraction and aggregation
├── data/
│   ├── corpus_csv/             # Source CSV partitions
│   ├── atributos/              # Feature matrices by corpus
│   ├── corpus_kaggle.xml
│   ├── corpus_uol.xml
│   ├── cria_corpus_kaggle.py
│   ├── cria_corpus_uol.py
│   └── uol-redacoes-xml/       # External corpus submodule
├── modelos_treinados/          # Main serialized models by corpus
├── modelos_treinados_boosting/ # Additional boosting experiments
├── analise/                    # Evaluation scripts and reports
├── treinamentos/               # Repeated training experiments
└── testaNovoModelo/             # Additional model experiments
```

## Getting started

### Prerequisites

- Python 3.11 is a suggested starting environment for the pinned dependencies (not a verified minimum version).
- Git and pip.
- Windows is recommended for the current revision because several scripts contain Windows-style file paths.

### Installation

```powershell
git clone --recurse-submodules https://github.com/GuiBarao/Machine-Learning-para-AAT.git
cd Machine-Learning-para-AAT
python -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install --upgrade pip
python -m pip install -r requirements.txt
```

The requirements include the Portuguese spaCy model directly. Verify installation with `python -m spacy validate`.

### Train a Random Forest model

From the repository root, use the existing feature matrix to train a separate experimental model without overwriting the committed artifacts:

```python
from pathlib import Path
from main import criar_modelo

output = Path("experiments")
output.mkdir(exist_ok=True)
score = criar_modelo(
    "data/atributos/kaggle/geral.csv",
    str(output / "kaggle_random_forest.pkl"),
    algoritmo="random_forest",
)
print(f"Test R²: {score:.4f}")
```

The current `main.py` entry point runs a specific boosting experiment and writes to an existing model path; it is not a complete retraining pipeline. Review script parameters before executing them. Rebuilding the XML corpora also requires care, since the preparation code appends records to the output files.

### Load an existing model

```python
import joblib
import numpy as np

model = joblib.load("modelos_treinados/kaggle/geral.pkl")
rows = np.loadtxt("data/atributos/kaggle/geral.csv", delimiter=",")
features = rows[:1, :-1]
print(model.predict(features))
```

This example demonstrates the prediction interface, not an independent model evaluation. Only load trusted serialized model artifacts; pickle/joblib files can execute code during deserialization.

## Integration with the web application

The [companion Django application](https://github.com/GuiBarao/Avaliacao-Automatica-de-Textos) contains its own feature extractors and serialized models under `modelos_am/`. It selects a model according to the user's chosen corpus and assessment criterion and returns a predicted score. Keeping feature order, preprocessing and dependency versions consistent is essential when replacing models in the application.

## Current scope and limitations

This repository preserves academic research and experimental scripts rather than a production-ready scoring service. Suggested improvements include:

- Standardize paths using `pathlib` for cross-platform execution.
- Consolidate experiment configuration and expose explicit command-line arguments.
- Add validation for empty or malformed texts and feature matrices.
- Replace broad exception handling in extraction loops with explicit error reporting.
- Verify training/inference feature parity and document dataset provenance, licensing and reproducibility.
- Review metric calculations and evaluation splits before making comparative performance claims.

Predictions are research outputs, not a replacement for qualified human assessment or a validated official grading system. Do not use real student data without appropriate authorization and privacy safeguards.

## Author and academic context

**Guilherme Barão Machado Xavier** — Information Systems, UEMS.

Undergraduate research: *Estudo da aplicação de IA para Avaliação Automática de Textos escolares* (PIBIC/UEMS/CNPq, 2024–2025).

Academic advisor: Prof. Dr. Cleber Valgas Gomes Mira.

Companion project: [Automated Essay Scoring — Django application](https://github.com/GuiBarao/Avaliacao-Automatica-de-Textos).
