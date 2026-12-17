# IoTShield

### Adversarial Robustness for IoT and IoMT Security

**Protecting IoT networks through intelligent adversarial defence.**

IoTShield is a research code and results repository for evaluating
adversarial robustness in Internet of Things (IoT) and Internet of
Medical Things (IoMT) intrusion-detection systems. The supplied
experiments include constrained traffic perturbations based on packet
padding and time stretching, alongside comparisons involving adversarial
training.

------------------------------------------------------------------------

## 1. Project Overview

This repository contains Python experiment scripts and supplementary CSV
outputs for experiments involving:

-   WUSTL-EHMS-IoMT
-   CICIoT

The experiments compare standard and adversarially trained classifiers
under the perturbation settings implemented in the supplied scripts.

## 2. Models Evaluated

The scripts include the following classifiers:

  Model                    Abbreviation
  ------------------------ --------------
  Logistic Regression      LR
  Random Forest            RF
  HistGradientBoosting     HGB
  Multi-Layer Perceptron   MLP

Refer to the experiment scripts for the exact model configurations and
evaluation settings.

## 3. Repository Structure

``` text
IoTShield/
├── code/
│   ├── exp.py
│   ├── expw.py
│   ├── ctl.py
│   ├── agg.py
│   ├── control.csv
│   ├── all_results.csv
│   ├── all_cats.csv
│   └── README.txt
├── data/
│   └── README.md
├── requirements.txt
├── .gitignore
└── README.md
```

-   `exp.py` --- CICIoT experiments.
-   `expw.py` --- WUSTL-EHMS-IoMT experiments.
-   `ctl.py` --- control experiments, including feature and
    adversarial-training comparisons.
-   `agg.py` --- aggregates experiment outputs.
-   `control.csv`, `all_results.csv`, `all_cats.csv` --- precomputed
    result tables supplied in the archive.

## 4. Experimental Workflow

The experiments cover two datasets and are run using the scripts below.

### WUSTL-EHMS-IoMT

Run from the `code/` directory:

``` bash
python expw.py 0 1 2 3 4
```

### CICIoT

Run the seed groups separately:

``` bash
python exp.py 0 1
python exp.py 2 3 4
```

### Aggregate and Control Analysis

After the experiment output files have been generated:

``` bash
python agg.py
python ctl.py
```

The aggregation script expects intermediate files named `res_w0.csv`,
`res_c0.csv`, `res_c2.csv`, `cat_w0.csv`, `cat_c0.csv`, and `cat_c2.csv`
in its working directory.

## 5. Requirements

The supplied project notes specify the following environment:

-   Python 3.12
-   NumPy 2.5.4
-   pandas 3.0.6
-   scikit-learn 1.9.1

Install the pinned dependencies:

``` bash
python -m pip install -r requirements.txt
```

## 6. Dataset Setup

The datasets are **not included** in this repository.

The scripts expect the dataset repositories and CICIoT CSV file to be
available under a common local parent directory.

1.  Obtain the WUSTL-EHMS-IoMT and CICIoT datasets from their original
    providers or the sources cited by the associated research paper.
2.  Place the WUSTL file `wustl-ehms-2020_with_attacks_categories.csv`
    inside the expected WUSTL dataset repository.
3.  Place the CICIoT CSV inside the dataset repository's `ex/`
    directory. The supplied loader searches for a path matching
    `profz*/ex/*.csv`.
4.  In `code/exp.py` and `code/expw.py`, update the variable `R` near
    the top of each script to point to your local parent directory. The
    original scripts contain the machine-specific path
    `/home/claude/r/`.

Check the original dataset terms, licenses, and citation requirements
before using or redistributing dataset files. The supplied archive does
not specify authoritative dataset repository URLs; consult the
associated paper for those references.

## 7. Results Included

The archive provides these precomputed CSV files:

  File                Description
  ------------------- ---------------------------------------------
  `control.csv`       Supplied control-experiment results
  `all_results.csv`   Supplied aggregated model-level results
  `all_cats.csv`      Supplied aggregated attack-category results

These are the outputs included in the supplied archive. Running the
experiment scripts may generate intermediate files; the precomputed
tables should not be assumed to refresh automatically.

## 8. Reproducibility Notes

-   Update the machine-specific dataset path before running the scripts.
-   Obtain and configure the external datasets separately.
-   Run the experiment scripts before running aggregation.
-   The repository contains supplied experimental outputs; it does not
    claim that the full pipeline has been independently reproduced from
    a clean environment.
-   Review the source scripts for exact preprocessing, perturbation
    budgets, model settings, and metric calculations.

## 9. Responsible Use and Data Availability

-   Do not upload private, confidential, or personally identifiable
    data.
-   Respect the licenses and terms of the original datasets.
-   Cite the original dataset publications and the associated research
    paper when using this code or results.
-   No software license is included. A license should only be added
    after confirming the right to license the code.

## 10. Citation

**Associated research paper:** Add the final paper title, author list,
publication venue, year, and DOI or preprint URL here when available.

Please also cite the original WUSTL-EHMS-IoMT and CICIoT dataset
publications according to their recommended citation formats.

------------------------------------------------------------------------

**Project:** IoTShield\
**Focus:** Adversarial robustness in IoT/IoMT intrusion detection\
**Contents:** Python experiment scripts and supplementary experimental
results
