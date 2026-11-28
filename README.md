# Multi-task Prediction of QKI Binding and eCLIP Peak Enrichment from RNA Sequence

**Shrey Khurana**  
**Machine Learning for Functional Genomics Final Project**

This project investigates whether predicting eCLIP peak enrichment as an auxiliary task improves sequence-based prediction of QKI-associated binding regions in HepG2 cells. I compare a 4-mer logistic regression baseline, a binary convolutional neural network (CNN), and a multi-task CNN. I also examine GC-content and transcript-region confounding and use Integrated Gradients to analyze the known QKI binding motif.

## Notebooks

- **`Data_Preparation_and_Training.ipynb`** — Data exploration, sequence extraction, negative sampling, GC matching, model training, and validation.
- **`Final_Analysis_and_Evaluation.ipynb`** — Transcript-region analysis, controlled sensitivity experiments, Integrated Gradients, and held-out test evaluation.

Both notebooks contain the experiment code, saved execution outputs, and explanatory Markdown headings.

## Data

**Google Drive:** https://drive.google.com/drive/folders/1LlNwTdJHu2L1IIMZh9yL9tslghfI6GKf?usp=sharing

The shared folder contains:

- `encode_eclip_idr.bed` — Original course-curated ENCODE eCLIP peak dataset.
- `qki_hepg2_gc_matched.csv` — Processed HepG2 dataset containing 20,022 sequences, with 10,011 QKI-positive examples and 10,011 other-RBP negatives.

The processed dataset includes strand-oriented 101-nucleotide sequences, genomic coordinates, class labels, GC counts, peak enrichment values, and chromosome-disjoint train, validation, and test assignments.

Other-RBP peaks are used as proxy negatives and are not experimentally confirmed QKI nonbinding sites.

## Environment and Reproducibility

The experiments were conducted in Kaggle using Python and the packages listed in `requirements.txt`. Python 3.13.18 and the listed dependency versions were recorded from a later Kaggle CPU session; model training used GPU acceleration.

To reproduce the experiments:

1. Add the original `encode_eclip_idr.bed` file as a Kaggle dataset and update `DATA_PATH` in `Data_Preparation_and_Training.ipynb`.
2. Run the first notebook to generate the processed data, intermediate results, and trained CNN checkpoints. The notebook also uses the publicly available UCSC hg38 reference genome and GENCODE v50 basic annotations.
3. Save the generated files from `/kaggle/working` and attach them as a Kaggle dataset for the second notebook. The first notebook saves some CSV and GENCODE annotation files in gzip-compressed form; decompress these to `.csv` and `.gtf` files before running the final notebook.
4. Update `DATA_PATH`, `OUTPUT_DIR`, and `GTF_PATH` in `Final_Analysis_and_Evaluation.ipynb` to point to the attached datasets, then run the notebook.

The final evaluation notebook uses intermediate files and PyTorch checkpoints produced by the training notebook. These checkpoints are not included in the shared data folder, so reproducing the evaluation from scratch requires running the training notebook first. The notebooks' saved outputs allow the reported results to be inspected without rerunning the experiments.

## Main Results

| Model | Original Test AP | Region-Controlled Test AP |
|---|---:|---:|
| 4-mer logistic regression | 0.9412 | 0.9300 |
| Binary CNN | 0.9616 ± 0.0011 | 0.9534 ± 0.0024 |
| Multi-task CNN | 0.9624 ± 0.0004 | 0.9551 ± 0.0006 |

CNN results are reported as mean ± standard deviation across five random seeds.

The multi-task model achieved test R² = 0.0619 ± 0.0101 for peak enrichment prediction. Both CNNs retained strong classification performance on a chromosome-, GC-, and transcript-region-matched test subset. However, the auxiliary enrichment task provided only a small and inconsistent improvement in classification performance.

The controlled test subset was derived from the original test split rather than an independent external dataset.
