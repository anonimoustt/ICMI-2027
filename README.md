# Which Habit to Change First?

A machine learning pipeline that links a lifestyle dataset of 2,500 teens with genome wide association summary
statistics for seven mental disorders through synthetic patients, ranks the habits of each patient with SHAP values,
and writes one joint mitigation suggestion per patient.
This repository holds the notebooks, data, results, pipeline figure and LaTeX source of the paper.

![Pipeline](figures/pipeline.png)

## Pipeline

1. **Data preparation.** A risk score is computed from five habits (sleep, screen time before sleep, daily social
   media use, stress and anxiety) and checked by a linear regression (R² = 1). Each teen is labelled 0, 1 or 2
   with cuts at the mean plus or minus half a standard deviation. From each of seven summary statistics files,
   1,800 variants are drawn and labelled 0 to 6, which gives 12,600 variants.
2. **Machine learning models and merged files.** A Random Forest is trained on each dataset. SHAP values explain
   every prediction, and the features are ranked by them.
3. **Synthetic patient data.** Each teen is treated as a patient and given a randomly chosen variant of one
   disorder. The pool has 700 patients, 100 per disorder, balanced across risk labels (34, 33 and 33).
4. **Five mitigation models.** A habit is primary if its SHAP rank is 1, secondary if 2 and tertiary if 3 or
   higher. One Random Forest per habit predicts this level.
5. **Joint mitigation suggestion.** The five predicted levels are combined into one written suggestion per patient.

The pairing of teens and variants is synthetic and carries no biological meaning. The suggestions are research
outputs, not medical advice.

## Repository layout

| Folder | Content |
|---|---|
| `notebooks/` | the six notebooks, numbered in the order they are run |
| `data/lifestyle/` | the Teen Mental Health dataset and the reference ranges of the five habits |
| `data/mental_disorder/` | 1,800 sampled variants per disorder (seven files) and the merged file |
| `results/` | every output file used in the paper, grouped by step |
| `figures/` | the pipeline in draw.io format and as PNG |
| `paper/` | the LaTeX source (`paper/files/`) and the compiled `paper.pdf` |

## Notebooks

| Notebook | Reads | Writes |
|---|---|---|
| `01_mental_disorder_csv_7` | the seven summary statistics files from the PGC download page (not included, about 2 GB) | `data/mental_disorder/*_K1800.csv`, `merged_samples_K1800.csv` |
| `02_mental_disorder_random_forest_7` | `data/mental_disorder/merged_samples_K1800.csv` | `results/mental_disorder/predictions_random_forest_7.csv` |
| `03_lifestyle_risk_score_and_labels` | `data/lifestyle/Teen_Mental_Health_Dataset.csv`, `data/lifestyle/Adolescent_Risk_Classification.pdf` | `results/lifestyle/Teen_Mental_Health_Dataset_with_risk_score.csv` |
| `04_lifestyle_random_forest_shap` | `results/lifestyle/Teen_Mental_Health_Dataset_with_risk_score.csv` | `results/lifestyle/lifestyle_merged_all_patients.csv` |
| `05_five_mitigation_joint` | `results/lifestyle/lifestyle_merged_all_patients.csv`, `results/mental_disorder/predictions_random_forest_7.csv` | `results/mitigation/*` |
| `06_demo_sleep_screen_joint` | the same two files | `results/demo_sleep_screen/*` (sleep and screen time only) |

Notebook 01 can be skipped: its outputs are already in `data/mental_disorder/`. Notebooks 02 to 06 run from the
files in this repository, in the order 03, 04, 02, 05, 06 (02 does not depend on 03 or 04).

## How to run

Every notebook detects where it runs, so no path needs to be edited. Notebooks 02 to 06 are saved with their outputs, so their results can be
read on GitHub without running them.

**On your own computer:**

```
pip install -r requirements.txt
cd notebooks
jupyter notebook
```

Open a notebook and run all cells. The inputs are read from `data/` and `results/`, and the outputs are written to
`results/`. The Colab cells (Drive mount and download) are skipped automatically.

**In Google Colab:**

1. Open a notebook in Colab.
2. Upload the input files (the file names under "Reads") to `/content`.
3. Run all cells. The last cell downloads the output files.

Every notebook uses a fixed seed of 42. Notebooks 02 to 06 were run from a fresh copy of this repository on
3 December 2026 with Python 3.13, pandas 3.0.5, NumPy 2.5.3, scikit-learn 1.9.1, SHAP 0.54.1 and pdfplumber
0.11.10, and reproduced every file in `results/` byte for byte. Other library versions may give small differences.

## Main results

| Model | Test set | Correct | Accuracy |
|---|---|---|---|
| Risk score check (linear regression) | 1,250 teens | | R² = 1 |
| Lifestyle model | 2,500 teens (two halves) | 2,420 | 96.8% |
| Mental disorder model | 6,300 variants | 6,300 | 100% |
| Mitigation model: sleep | 350 patients | 310 | 88.6% |
| Mitigation model: screen time before sleep | 350 patients | 331 | 94.6% |
| Mitigation model: social media | 350 patients | 240 | 68.6% |
| Mitigation model: stress | 350 patients | 309 | 88.3% |
| Mitigation model: anxiety | 350 patients | 228 | 65.1% |

The mental disorder model separates the studies through study specific columns, not through biology. The high
accuracy for sleep and screen time comes mostly from predicting tertiary, the most common level; the rare primary
and secondary levels of sleep, screen time and social media are mostly missed. Because teens are assigned to disorders at random within each risk label, the disorder carries no
information about the levels beyond the risk label. For 20 reported test patients, 86 of the 100 mitigation levels are predicted
correctly, and all five are correct for 11 patients. The joint suggestions of 8 of them, one per disorder plus
both high risk patients, are in `results/mitigation/joint_mitigation_table_K20.csv` (Table IV of the paper).

## Data sources

* **Lifestyle data:** Teen Mental Health dataset, Kaggle,
  https://www.kaggle.com/datasets/webkumar/teen-mental-health
* **Genetic data:** Psychiatric Genomics Consortium, https://pgc.unc.edu/for-researchers/download-results/.
  The seven studies were published in *Nature Genetics*:
  ADHD (Demontis et al., 2023), bipolar disorder (Mullins et al., 2021), anxiety disorders (Strom et al., 2026),
  autism (Grove et al., 2019), schizophrenia (Lam et al., 2019), anorexia nervosa (Watson et al., 2019) and
  major depressive disorder (Wray et al., 2018). Full references are in `paper/files/references.bib`.

Please cite these studies when using the data, and check the terms of both sources before redistributing it.

## Building the paper

```
cd paper
export TEXINPUTS=./files//: BIBINPUTS=./files//:
pdflatex files/main.tex && bibtex main && pdflatex files/main.tex && pdflatex files/main.tex
```

The class file `IEEEtran.cls` is part of TeX Live (package `texlive-publishers`) and of Overleaf.
