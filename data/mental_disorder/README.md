# Mental disorder data (not included)

The PGC terms of use do not allow the summary statistics to be posted anywhere else, so the files of this folder are not part of the repository.

To create them:

1. Download the summary statistics of the seven disorders from the Psychiatric Genomics Consortium,
   https://pgc.unc.edu/for-researchers/download-results/ (ADHD, bipolar disorder, anxiety disorders, autism,
   schizophrenia, eating disorders (anorexia nervosa) and major depressive disorder; the studies are listed in the main README).
2. Run `notebooks/01_mental_disorder_csv_7.ipynb`. It draws 1,800 variants per disorder with seed 42 and writes
   `<Disorder>_K1800.csv` for each disorder and `merged_samples_K1800.csv` into this folder.
