# SARS-CoV-2 Sequence Clustering

Groups SARS-CoV-2 receptor-binding-domain (RBD) DNA sequences into clusters using **DBSCAN** with **Levenshtein (edit) distance**, to find related strains and flag outliers.

## How It Works

1. Load the sequences from a CSV file.
2. Compute the pairwise Levenshtein distance between every pair of sequences.
3. Run DBSCAN on the precomputed distance matrix.
4. Score the clustering with the silhouette score, print each cluster, and plot clusters vs. outliers.

## Tech Stack

- Python 3.11
- pandas, NumPy
- scikit-learn (DBSCAN, silhouette score)
- Levenshtein
- Matplotlib

## Project Structure

```
Source_Code_of_Project.py                   # clustering script
requirements.txt                            # Python dependencies
Output of the Code.pdf                      # sample output
Software_Packages and How to run code.txt   # original setup notes
```

## Getting Started

### 1. Install

```bash
pip install -r requirements.txt
```

### 2. Add the data

Place `Covid_19_sample.csv` in the project folder (not included in this repo). It needs two columns:

| Column | Contents |
|---|---|
| `header` | Sequence metadata (origin, strain ID) |
| `rbd_dna` | RBD DNA sequence |

### 3. Run

```bash
python Source_Code_of_Project.py
```

## Parameters

Set at the top of the script:

| Parameter | Default | Meaning |
|---|---|---|
| `eps` | `1` | Max edit distance for two sequences to count as neighbors |
| `min_samples` | `2` | Minimum sequences needed to form a cluster |

## Output

- Average silhouette score (clustering quality)
- Number of clusters, with the sequence IDs in each
- Outlier sequences that don't fit any cluster
- A scatter plot of clusters and outliers

See `Output of the Code.pdf` for a sample run.

## Why It Matters

Clustering similar sequences helps track how the virus evolves and spreads, and can support vaccine and treatment research.
