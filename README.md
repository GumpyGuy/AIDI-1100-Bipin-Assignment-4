# AIDI-1100 Assignment 4

Reproducible pipeline for the Queens residential-sale classifier. The A4
specification is in [AGENTS.md](AGENTS.md); source datasets are intentionally
not included in this repository.

## Setup

Use Python 3.11 on Windows:

```powershell
py -3.11 -m venv .venv
.\.venv\Scripts\python -m pip install --upgrade pip
.\.venv\Scripts\python -m pip install -r requirements-lock.txt
```

Place the unmodified source files in `data\raw\`:

- `2024_queens.xlsx`
- `2025_queens.xlsx`
- `pluto_24v2.csv`

Raw data is ignored by Git. Keep the official PLUTO 24v2 release and its
provenance with the local input files.

## Run

```powershell
.\.venv\Scripts\python -m queens_a4.pipeline `
  --sales-2024 data\raw\2024_queens.xlsx `
  --sales-2025 data\raw\2025_queens.xlsx `
  --pluto data\raw\pluto_24v2.csv
```

The pipeline writes acceptance checks, experiments, the selected model and
metadata under `artifacts\`, plus `reports\A4.md` and an inference example.
The six-month 2025 holdout is evaluated only after selection from January-June
cross-validation. ROC-AUC is the approved selection metric; average precision
and the precision-recall curve are also reported.

## Verify

```powershell
.\.venv\Scripts\python -m pytest
```

The five model inputs are fixed in `queens_a4.features.FEATURE_NAMES`; the
feature generator does not accept or derive sale price.
