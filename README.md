# Machine Learning Based Multi-Data Analysis Integrating Human Behavior and Genomic Variants

Code and results of the IEEE ICMI 2027 paper. A machine learning pipeline links a public lifestyle dataset of
2,500 teens with GWAS summary statistics of seven mental disorders through synthetic patient data, ranks the habits
of each patient with SHAP values, and writes one joint mitigation suggestion per patient.

![Pipeline](figures/pipeline.png)

## Pipeline

1. **Data preparation and risk score check.** A risk score is computed from five habits (sleep, screen time before
   sleep, daily social media use, stress and anxiety) and checked by regression (linear regression, R² = 1). Each
   patient is labelled 0, 1 or 2 with cuts at the mean plus or minus half a standard deviation. From each of seven
   PGC summary statistics files, 1,800 variants are drawn and labelled 0 to 6, which gives 12,600 variants.
2. **Machine learning models and merged files.** A Random Forest is trained on each dataset. SHAP values explain
   every prediction, and the features are ranked by them.
3. **Synthetic patient data.** 700 patients (100 per disorder, balanced across risk labels) are each given a randomly
   chosen variant of one disorder, without repetition. The pairing carries no biological meaning.
4. **Five mitigation models.** A habit is primary if its SHAP rank is 1, secondary if 2 and tertiary if 3 or higher.
   One Random Forest per habit predicts this level.
5. **Joint mitigation suggestion.** The five levels of each correctly predicted test patient are combined into one
   written suggestion.

The suggestions are research outputs from synthetic patients, not medical advice.

## Repository layout

| Folder | Content |
|---|---|
| `notebooks/` | seven notebooks, numbered as described below |
| `data/lifestyle/` | the Teen Mental Health dataset and the reference ranges of the five habits |
| `data/mental_disorder/` | empty: the PGC files must be downloaded (see the README in the folder) |
| `data/pgmhd/` | empty: the excluded Kaggle dataset must be downloaded (see the README in the folder) |
| `results/` | the output files used in the paper, grouped by step |
| `figures/` | the pipeline in draw.io format and as PNG |
| `paper/` | the LaTeX source (`paper/files/`) and the compiled `paper.pdf` |

## Notebooks

| Notebook | Reads | Writes |
|---|---|---|
| `01_mental_disorder_csv_7` | the seven PGC summary statistics files (downloaded, about 2 GB) | `data/mental_disorder/*_K1800.csv`, `merged_samples_K1800.csv` |
| `02_mental_disorder_random_forest_7` | `data/mental_disorder/merged_samples_K1800.csv` | `results/mental_disorder/predictions_random_forest_7.csv` |
| `03_lifestyle_risk_score_and_labels` | `data/lifestyle/Teen_Mental_Health_Dataset.csv`, `data/lifestyle/Adolescent_Risk_Classification.pdf` | `results/lifestyle/Teen_Mental_Health_Dataset_with_risk_score.csv`, `risk_score_check_regression.csv` |
| `04_lifestyle_random_forest_shap` | `results/lifestyle/Teen_Mental_Health_Dataset_with_risk_score.csv` | `results/lifestyle/lifestyle_merged_all_patients.csv` |
| `05_five_mitigation_joint` | `results/lifestyle/lifestyle_merged_all_patients.csv`, `results/mental_disorder/predictions_random_forest_7.csv` | `results/mitigation/*_K700.csv`, `joint_mitigation_table_paper.csv` |
| `06_demo_sleep_screen_joint` | the same two files as notebook 05 | `results/demo_sleep_screen/*` (a small demo with two habits and 20 patients) |
| `07_pgmhd_vs_pgc_comparison` | `data/pgmhd/PsyGenome_MHD.csv`, `data/mental_disorder/merged_samples_K1800.csv` | `results/comparison/pgmhd_vs_pgc.csv` |

Run order: 01, 02, 03, 04, 05, then 06 and 07. Notebooks 03 and 04 run directly from this repository.
Notebooks 01, 02, 05, 06 and 07 need the PGC files, and notebook 07 also needs the PG-MHD file, because the terms
of these sources do not allow the data to be posted here. Every notebook is saved with its outputs, so all results
can be read on GitHub without running anything. Every code line is commented, and each cell is introduced by a
short description.

## How to run

**On your own computer:**

```
pip install -r requirements.txt
cd notebooks
jupyter notebook
```

Open a notebook and run all cells. The inputs are read from `data/` and `results/`, and the outputs are written
to `results/`. No path needs to be edited.

**In Google Colab:** open a notebook, upload the input files listed under "Reads" to `/content`, and run all cells.

Every notebook uses a fixed seed of 42. The notebooks were run with Python 3.13, pandas 3.0.5, NumPy 2.5.3,
SciPy 1.18.1, scikit-learn 1.9.1, SHAP 0.54.1 and pdfplumber 0.11.10. Other library versions may give small
differences.

## Main results

| Model | Test set | Correct | Accuracy |
|---|---|---|---|
| Risk score check (linear regression) | 1,250 patients | | R² = 1 |
| Lifestyle model | 2,500 patients (two halves) | 2,420 | 96.8% |
| Mental disorder model | 6,300 variants | 6,300 | 100% |
| Excluded PG-MHD data (same model settings) | 250 records | 71 | 28.4% |
| Mitigation model: sleep | 350 patients | 310 | 88.6% |
| Mitigation model: screen time before sleep | 350 patients | 331 | 94.6% |
| Mitigation model: social media | 350 patients | 240 | 68.6% |
| Mitigation model: stress | 350 patients | 309 | 88.3% |
| Mitigation model: anxiety | 350 patients | 228 | 65.1% |

* The mental disorder model separates the seven studies through study specific columns (for example sample sizes
  and case and control allele frequencies), not through biology.
* PG-MHD was excluded: its values indicate that it is synthetic, its features are almost uncorrelated with each other (mean |r| 0.04) and
  with the diagnosis (mean correlation ratio 0.07, the same as for random numbers), and its accuracy is close to
  the share of the most common diagnosis (27.2%). See `results/comparison/pgmhd_vs_pgc.csv`.
* The high accuracies for sleep and screen time come mostly from the tertiary level, which most patients have.
* Of the 350 test patients, 136 have all five levels predicted correctly and receive a joint mitigation
  suggestion. The table of the paper shows 5 of them (patients 597, 1045, 834, 710 and 1022), covering all four
  pairs of primary and secondary habits and all three risk labels
  (`results/mitigation/joint_mitigation_table_paper.csv`).

## Data sources

* **Lifestyle data:** Teen Mental Health dataset, Kaggle, https://www.kaggle.com/datasets/webkumar/teen-mental-health
* **Genetic data:** Psychiatric Genomics Consortium, https://pgc.unc.edu/for-researchers/download-results/.
  The seven studies were published in *Nature Genetics*: ADHD (Demontis et al., 2023), bipolar disorder
  (Mullins et al., 2021), anxiety disorders (Strom et al., 2026), autism (Grove et al., 2019), schizophrenia
  (Lam et al., 2019), anorexia nervosa (Watson et al., 2019) and major depressive disorder (Wray et al., 2018).
* **Excluded data:** PsyGenome Mental Health Dataset (PG-MHD), Kaggle,
  https://www.kaggle.com/datasets/ziya07/psygenome-mentalhealth-dataset-pg-mhd

Full references are in `paper/files/ref.bib`. Please cite the original studies when using the data.

## Building the paper

```
cd paper
export TEXINPUTS=./files//: BIBINPUTS=./files//:
pdflatex files/main.tex && bibtex main && pdflatex files/main.tex && pdflatex files/main.tex
```

On Overleaf, upload the `files` folder and set `files/main.tex` as the main document.

The class file `IEEEtran.cls` is part of TeX Live (package `texlive-publishers`) and of Overleaf.
