# DGTPC-Net OULAD Reproduction Package

This repository contains the source code, configuration files, dataset references, model documentation, and fold-specific checkpoints for the DGTPC-Net reproduction package based on the Open University Learning Analytics Dataset (OULAD).

This README describes only the contents of the code package and does not report experimental performance or numerical results.

## Repository Structure

```text
code/
├── configs/
│   ├── reproduction_config.json
│   ├── requirements.txt
│   └── stage2_config_original.json
├── data/
│   ├── DATA_LINKS.md
│   └── expected_raw_files.csv
├── models/
│   ├── MODEL_CARD.md
│   ├── strict_group_first50_fold1_DGTPC-Net.pt
│   ├── strict_group_first50_fold2_DGTPC-Net.pt
│   ├── strict_group_first50_fold3_DGTPC-Net.pt
│   ├── strict_group_first50_fold4_DGTPC-Net.pt
│   └── strict_group_first50_fold5_DGTPC-Net.pt
└── src/
    ├── run_iteration_v2.py
    ├── run_reproduction.py
    ├── run_stage2_cv.py
    ├── run_stage3_experiments.py
    └── __pycache__/
```

## Configuration Files

### `configs/reproduction_config.json`

Contains the main reproduction metadata, including:

- project and model identifiers;
- OULAD dataset source information;
- required raw data files;
- task and label definitions;
- cross-validation protocol settings;
- leakage-control rules;
- DGTPC-Net hyperparameters;
- recorded software and hardware environment metadata.

### `configs/stage2_config_original.json`

Contains the original Stage 2 experiment configuration, including:

- run and seed settings;
- Python, PyTorch, CUDA, and GPU metadata;
- task definition;
- dataset and prediction-horizon settings;
- group-aware cross-validation protocol;
- model naming information;
- data-audit and feature-policy metadata.

### `configs/requirements.txt`

Lists the Python dependencies used by the package:

- NumPy;
- pandas;
- PyArrow;
- SciPy;
- scikit-learn;
- PyTorch;
- XGBoost;
- LightGBM;
- CatBoost;
- Matplotlib;
- python-docx.

## Data Files

### `data/DATA_LINKS.md`

Provides:

- the official OULAD dataset page;
- the direct dataset archive source;
- the expected dataset checksum;
- the required raw CSV file list;
- the expected raw-data directory arrangement.

The full OULAD dataset is not included in this code package.

### `data/expected_raw_files.csv`

Contains the raw-data manifest used for dataset validation, including:

- required file names;
- expected row-count metadata;
- package-inclusion indicators.

The package expects the following OULAD CSV files:

```text
assessments.csv
courses.csv
studentAssessment.csv
studentInfo.csv
studentRegistration.csv
studentVle.csv
vle.csv
```

## Model Files

### `models/MODEL_CARD.md`

Contains model-level documentation for DGTPC-Net, including:

- the full academic model name;
- the model abbreviation;
- the prediction task;
- the evaluation protocol description;
- the list of included checkpoint files;
- the source file containing the architecture implementation.

### Fold-Specific Checkpoints

The `models/` directory contains five PyTorch checkpoint files:

```text
strict_group_first50_fold1_DGTPC-Net.pt
strict_group_first50_fold2_DGTPC-Net.pt
strict_group_first50_fold3_DGTPC-Net.pt
strict_group_first50_fold4_DGTPC-Net.pt
strict_group_first50_fold5_DGTPC-Net.pt
```

These files correspond to the fold-specific DGTPC-Net models stored for the strict group-aware first-50% protocol.

## Source Code

### `src/run_reproduction.py`

Acts as the package-level entry point. It contains code for:

- validating the required OULAD raw files;
- checking raw-file row counts;
- setting the raw-data directory for child processes;
- dispatching the available reproduction tasks.

The supported task categories defined in this script are:

- data checking;
- strict Stage 2 execution;
- full Stage 2 execution;
- Stage 3 execution.

### `src/run_stage2_cv.py`

Contains the main Stage 2 data-processing and cross-validation framework, including:

- OULAD table loading;
- prediction-horizon construction;
- feature engineering;
- sequence-feature construction;
- categorical and numerical preprocessing;
- group-aware fold generation;
- inner training/validation splitting;
- evaluation utility functions;
- baseline machine-learning models;
- deep-learning baseline models;
- the temporal prototype calibration model implementation used in the Stage 2 framework;
- fold index saving;
- configuration and report generation utilities.

### `src/run_iteration_v2.py`

Contains the DGTPC-Net implementation and its Stage 2 execution pipeline, including:

- the `DistillationGuidedTemporalPrototypeCalibrationNetwork` class;
- tabular residual encoding;
- temporal sequence encoding;
- temporal attention and convolution branches;
- reliability-feature encoding;
- gated representation fusion;
- trainable prototype memory;
- risk and calibration heads;
- CatBoost teacher-probability generation;
- fold-level data preparation;
- model training and epoch selection;
- protocol-specific execution;
- checkpoint and report output logic.

### `src/run_stage3_experiments.py`

Contains the extended experiment pipeline, including code for:

- held-out module evaluation;
- temporal transfer evaluation;
- ablation experiments;
- robustness analysis;
- calibration analysis;
- statistical significance testing;
- branch-level explainability analysis;
- feature-importance export;
- figure generation;
- structured report generation.

### `src/__pycache__/`

Contains Python bytecode cache files generated by the interpreter. These files are not required for reading or modifying the source code.

## Package Boundary

The current package includes:

- source code;
- configuration files;
- data-source documentation;
- raw-file validation metadata;
- model documentation;
- five fold-specific PyTorch checkpoints.

The current package does not include:

- the full OULAD raw dataset;
- third-party datasets;
- generated experiment-result tables;
- generated figures;
- generated reports;
- environment or virtual-environment folders.
