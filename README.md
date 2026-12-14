# Multi-task Prediction of QKI Binding and eCLIP Peak Enrichment from RNA Sequence

**Shrey Khurana**  
**Machine Learning for Functional Genomics Final Project**

This project investigates whether predicting eCLIP peak enrichment as an auxiliary task improves sequence-based prediction of QKI-associated binding regions in HepG2 cells.

I compare a known-motif logistic regression baseline, a 4-mer logistic regression baseline, a binary convolutional neural network (CNN), and a multi-task CNN. I also investigate GC-content and transcript-region confounding and use Integrated Gradients to examine the established QKI recognition motif and nearby UAAY half-sites.

## Notebooks

The project consists of three notebooks, organized in the order of the experiments:

1. **`Data_Preparation_and_Training.ipynb`** — Dataset exploration, sequence extraction, negative sampling, GC matching, baseline models, CNN training, and validation.

2. **`Final_Analysis_and_Evaluation.ipynb`** — Transcript-region annotation, controlled sensitivity analyses, Integrated Gradients, and held-out test evaluation.

3. **`Motif_Baseline_and_Attribution_Analysis.ipynb`** — Known-motif logistic regression baseline, bipartite motif analysis, half-site attribution, and updated classification and attribution figures.

Each notebook includes the experiment code, saved execution outputs, and explanatory documentation.

## Data

**Google Drive:** https://drive.google.com/drive/folders/1LlNwTdJHu2L1IIMZh9yL9tslghfI6GKf?usp=sharing

The shared folder contains:

- `encode_eclip_idr.bed` — Original course-curated ENCODE eCLIP peak dataset.
- `qki_hepg2_gc_matched.csv` — Processed HepG2 dataset containing 20,022 sequences, with 10,011 QKI-positive examples and 10,011 other-RBP negatives.

The processed dataset includes strand-oriented 101-nucleotide sequences, genomic coordinates, class labels, GC counts, peak enrichment scores, and chromosome-disjoint training, validation, and test assignments.

Other-RBP peaks are used as proxy negatives and are not experimentally confirmed QKI nonbinding sites.

The underlying ENCODE eCLIP resource is described in Van Nostrand et al., *A large-scale binding and functional map of human RNA-binding proteins*, Nature 583, 711–719 (2020).

## Environment

The experiments were conducted in Kaggle using Python and the packages listed in `requirements.txt`.

Python 3.13.18 and the pinned dependency versions were recorded in a later Kaggle CPU session. CNN training was performed using GPU acceleration.

## Reproducing the Experiments

The notebooks use Kaggle-specific file paths. To reproduce the complete workflow, run them in the order described below.

### Step 1 — Data Preparation and Training

1. Download `encode_eclip_idr.bed` from the Google Drive folder and attach it as a Kaggle dataset.
2. Update `DATA_PATH` in `Data_Preparation_and_Training.ipynb` to point to the BED file.
3. Run the notebook to perform preprocessing, sequence extraction, negative sampling, GC matching, and model training.

The notebook also uses the UCSC hg38 reference genome and GENCODE v50 basic annotations, downloading these resources when required.

Save the generated outputs from `/kaggle/working`, including:

- `qki_hepg2_gc_matched.csv.gz`
- `qki_region_annotations.csv.gz`
- `qki_cnn_replicates.csv`
- Trained CNN checkpoints (`.pt` files)
- `gencode.v50.basic.annotation.gtf.gz`

### Step 2 — Final Analysis and Evaluation

1. Attach the outputs from Step 1 as a Kaggle input dataset.
2. Update `DATA_PATH`, `OUTPUT_DIR`, and `GTF_PATH` in `Final_Analysis_and_Evaluation.ipynb` to match the attached datasets.
3. Run the notebook to reproduce the transcript-region analysis, controlled sensitivity experiments, Integrated Gradients, and held-out test results.

The notebook expects the matched dataset and region annotations as uncompressed CSV files. Decompress the corresponding `.csv.gz` files if necessary. The GENCODE annotation can be supplied as an uncompressed `.gtf` file.

Save the resulting outputs, including:

- `qki_hepg2_gc_region_annotated.csv.gz`
- `qki_hepg2_region_gc_matched_sensitivity.csv.gz`
- `qki_final_test_region_gc_matched.csv.gz`
- `qki_ig_binary_cnn_seed42.npy`
- `qki_ig_multi_task_cnn_seed42.npy`
- `qki_final_test_summary.csv`
- `qki_final_test_region_gc_sensitivity.csv`

### Step 3 — Motif Baseline and Attribution Analysis

1. Attach the outputs from Step 2 as a Kaggle input dataset.
2. Update `DATA_DIR` in `Motif_Baseline_and_Attribution_Analysis.ipynb` to point to that dataset.
3. Run the notebook to reproduce the motif-count logistic regression baseline, half-site attribution analysis, and updated figures.

The three processed input datasets may be supplied as `.csv` or `.csv.gz`. The saved model-evaluation results should be supplied as uncompressed `.csv` files.

This notebook runs on CPU and does not require retraining the CNNs. Its outputs include evaluation tables, attribution analyses, and PNG/PDF figures.

The intermediate outputs required by Steps 2 and 3 can be regenerated by running the preceding notebooks. The complete workflow requires CNN training in Step 1, but the reported results can be inspected through the saved notebook outputs without rerunning the experiments.

## Main Results

| Model | Original Test AP | Region-Controlled Test AP |
|---|---:|---:|
| Motif-count logistic regression | 0.8808 | 0.8817 |
| 4-mer logistic regression | 0.9412 | 0.9300 |
| Binary CNN | 0.9616 ± 0.0011 | 0.9534 ± 0.0024 |
| Multi-task CNN | 0.9624 ± 0.0004 | 0.9551 ± 0.0006 |

CNN results are reported as mean ± standard deviation across five random seeds.

Both CNNs outperformed the known-motif and 4-mer baselines and retained strong classification performance after controlling for chromosome, GC content, and transcript region.

Integrated Gradients highlighted the established ACUAAY motif and nearby UAAY half-sites. The multi-task model achieved test R² = 0.0619 ± 0.0101 for enrichment regression, but auxiliary enrichment supervision provided only a small and inconsistent improvement in classification.

The region-controlled test subset was derived from the original held-out test data rather than an independent external dataset.
