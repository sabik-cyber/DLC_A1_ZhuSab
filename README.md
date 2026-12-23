# DLC Assignment 1: Leakage-Free Data Preparation and MLP-Based Intrusion Detection

Team: Sabina Turatbek & Inzhu Zhakuova · Repository: https://github.com/sabik-cyber/DLC_A1_ZhuSab

## Data
1. Get `MachineLearningCSV.zip` from the official CIC-IDS2017 page (registration form) or from the unofficial mirror
   https://huggingface.co/datasets/bencorn/CICIDS2017 (`csvs/MachineLearningCSV.zip`).
2. Check it: `md5sum MachineLearningCSV.zip` should print `4f83860afbf29cac8163854095bf6cf7`
   (the sum of our copy; compare it with the official `MachineLearningCSV.md5` if you have it).
3. Unpack it so that the eight CSV files are in `data/MachineLearningCVE/`. For another location set `CIC_DATA_DIR`.

The dataset must not be committed or uploaded to Moodle (`data/` and `*.zip` are in `.gitignore`).

## Run
Python 3.12 or newer (tested on 3.13).

```bash
pip install -r requirements.txt
mkdir -p data && unzip MachineLearningCSV.zip -d data
jupyter nbconvert --to notebook --execute --inplace 01_detector.ipynb
jupyter nbconvert --to notebook --execute --inplace 02_leakage_experiment.ipynb
```

Run notebook 01 first: notebook 02 reads its clean test metrics. The notebooks write to `figures/` and `artifacts/`.

## Seeds
NumPy, scikit-learn, splits and subsampling: 42. MLP (PyTorch): 42, 43, 44.

## Hardware and run time
2 CPU cores (Intel Xeon, 2.1 GHz), 8 GB RAM, no GPU: about 36 minutes for notebook 01 and 11 minutes for notebook 02. Close other programs on an 8 GB computer.
Notebook 02 repeats the settings chosen in notebook 01 as constants; update them if you change the search.
Exact MLP numbers may change slightly on another CPU or with another number of threads.

## Files
| Path | Content |
|---|---|
| `01_detector.ipynb` | Tasks 1 to 5, executed |
| `02_leakage_experiment.ipynb` | Task 6, executed |
| `artifacts/split_manifest.npz`, `.json` | Row indices per split, column list and checksums |
| `artifacts/test_metrics.csv`, `naive_vs_clean.csv` | Result tables |
| `artifacts/mlp_seed*.pt` | Best MLP checkpoints |
| `figures/` | Plots |
| `report/` | Report source (LaTeX, IEEE template), its figures and the PDF; can be uploaded to Overleaf as it is |

Rebuild the splits from the manifest: concatenate the CSV files in the order of `file_order` (JSON), then select rows with
`np.load("artifacts/split_manifest.npz")["train"]` (also `val`, `test`).
