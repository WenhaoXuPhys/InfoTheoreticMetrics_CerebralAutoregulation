# Information-theoretic cerebrovascular reactivity in TBI

Code and de-identified data to reproduce the main figures of *"Beyond correlation: an information-theoretic framework for robust multivariate monitoring of cerebrovascular reactivity"* (*npj Digital Medicine*).

Information-theoretic measures of cerebrovascular reactivity (bvDx, tvJDx) from
ABP/ICP/EtCO₂ signals, related to outcome (GOS) in a 233-patient TBI cohort, with piglet validation.

## Contents
- **`Data/`** — de-identified, plot-ready CSVs (integer patient IDs; no raw signals or demographics).
- **`Code/`** — notebooks + R/Python that reproduce each figure from `Data/`. See `Code/README.md`.

## Run
```bash
cd Code && pip install -r requirements.txt   # or: conda env create -f environment.yml
cd notebooks && jupyter lab                   # notebooks read ../../Data via relative paths
