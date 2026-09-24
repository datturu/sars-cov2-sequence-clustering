# SARS-CoV-2 Sequence Clustering (DBSCAN + Levenshtein)

This project aims to cluster a set of bio-sequences from SARS-CoV-2 viruses using density-based
clustering with the Levenshtein distance metric. The Levenshtein distance is a method for
comparing two strings and can be used to classify biological sequences. A method known as
density-based clustering locates clusters in datasets by locating regions with large concentrations
of data points. By applying density-based clustering with the Levenshtein distance, this project
seeks to group similar bio-sequences together and identify potential relationships between
different strains of the SARS-CoV-2 virus. This approach has potential applications in
understanding the evolution and spread of the virus, as well as aiding in the development of
vaccines and treatments.


## How to Run

1. Install dependencies (Python 3.11):
   ```bash
   pip install -r requirements.txt
   ```
2. Place the input file `Covid_19_sample.csv` in the project folder. It needs a `header` column (sequence metadata) and an `rbd_dna` column (the RBD DNA sequence).
3. Run:
   ```bash
   python Source_Code_of_Project.py
   ```
   The script prints the silhouette score, the clusters and outliers, then shows a scatter plot. Sample output is in `Output of the Code.pdf`.

Tune `eps` (max Levenshtein distance between neighbors) and `min_samples` at the top of the script.
