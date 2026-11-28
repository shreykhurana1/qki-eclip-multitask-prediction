# QKI Binding and eCLIP Enrichment Prediction

**Shrey Khurana**  
Columbia University — Machine Learning for Functional Genomics

This project investigates whether eCLIP peak enrichment provides useful auxiliary supervision for predicting QKI binding from RNA sequence. I compare a 4-mer logistic regression baseline, a binary convolutional neural network (CNN), and a multi-task CNN. I also examine GC-content and transcript-region confounding and use Integrated Gradients to analyze the known QKI binding motif.

## Notebooks

- **`Data_Preparation_and_Training.ipynb`** — Data exploration, sequence extraction, negative sampling, GC matching, model training, and validation.
- **`Final_Analysis_and_Evaluation.ipynb`** — Transcript-region analysis, controlled sensitivity experiments, Integrated Gradients, and final held-out evaluation.

Both notebooks include their original code, saved results, and explanatory Markdown headings.

## Data

**Google Drive:** https://drive.google.com/drive/folders/1tHEDEjSTfc83Q7q6hh-Rf9eTr2CyZ5Iy?usp=sharing

The shared folder contains:

- `encode_eclip_idr.bed` — Original course-curated ENCODE eCLIP peak dataset.
- `qki_hepg2_gc_matched.csv.gz` — Processed HepG2 dataset containing 20,022 sequences, equally divided between QKI-positive and other-RBP negative examples.

The processed dataset includes 101-nucleotide sequences, genomic coordinates, class labels, GC counts, enrichment values, and chromosome-disjoint train, validation, and test assignments.

Other-RBP peaks are used as proxy negatives and are not experimentally confirmed QKI nonbinding sites.

## Environment

The notebooks were developed in Kaggle using Python and the dependencies listed in `requirements.txt`.

Python 3.13.18 and the pinned package versions were recorded from a later Kaggle CPU session. The original model training was performed using GPU acceleration.

## Reproducing the Experiments

1. Download the original `encode_eclip_idr.bed` dataset from the shared Google Drive folder and make it available to Kaggle. Update `DATA_PATH` in the first notebook to point to its location.
2. Run `Data_Preparation_and_Training.ipynb`. The notebook uses the UCSC hg38 reference genome and GENCODE v50 basic annotations, downloading them when required. Internet access or locally available reference files is necessary.
3. Save the first notebook's generated outputs, including the processed CSV files, model checkpoints, and validation results.
4. Make those outputs available to `Final_Analysis_and_Evaluation.ipynb`. The second notebook expects the processed matched dataset and region annotations as uncompressed `.csv` files, the GENCODE annotation as an uncompressed `.gtf` file, and the trained PyTorch checkpoints.
5. Update `DATA_PATH`, `OUTPUT_DIR`, and `GTF_PATH` in the first cell of the final evaluation notebook to match the attached Kaggle datasets, then run the notebook.

The notebooks use Kaggle-specific file paths. The final evaluation notebook requires intermediate outputs from the training notebook and cannot be executed independently using only the shared processed CSV.

## Results

| Model | Original Test AP | Region-Controlled Test AP |
|---|---:|---:|
| 4-mer logistic regression | 0.9412 | 0.9300 |
| Binary CNN | 0.9616 ± 0.0011 | 0.9534 ± 0.0024 |
| Multi-task CNN | 0.9624 ± 0.0004 | 0.9551 ± 0.0006 |

CNN results represent mean ± standard deviation across five seeds.

The multi-task model achieved test R² = 0.0619 ± 0.0101 for peak enrichment prediction. Although both CNNs retained strong classification performance after transcript-region and GC matching, the auxiliary enrichment task provided only a small and inconsistent classification improvement.

The region-controlled test subset was drawn from the original test set rather than an independent external dataset.
