# AI-Based Network Intrusion Detection on IDS2025

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/ASunny2021/ids2025-ai-nids/blob/main/IDS2025_AI_NIDS.ipynb)

Practical investigation for **Artificial Intelligence in Cyber Security, Part B** (University College Birmingham).
*Author: BABATUNDE S. ADELOWOTAN, student ID: ADE24225929*

**Research question:** How effectively do supervised and unsupervised machine learning models detect malicious
network flows in IDS2025, and how far does that performance hold for an attack family the model never saw during
training?

## What the notebook does

| Stage | Notebook cells | Method |
| --- | --- | --- |
| Validate and clean | 1–7 | Column standardisation, NaN and infinity removal, impossible values, duplicates, constant and repeated columns, all logged |
| Fair evaluation | 8–12 | Stratified 75/25 train/test split (seed 42); 5-fold cross-validation **inside the training set** to choose the model and threshold |
| Supervised detection | 13–16 | Majority and one-rule baselines, Logistic Regression, Decision Tree, Random Forest; confusion matrices, ROC/PR curves, multiclass family detection, feature importance, readable tree rules |
| Unsupervised detection | 17–19 | Isolation Forest trained on normal traffic only; a hybrid that alerts if either detector alerts |
| Stress tests | 20–24 | Unseen attack families (zero-day simulation), destination-port shortcut, realistic base rate, evasion, label poisoning |
| Evidence | 25 | All figures saved to `outputs/figures`, all tables to `outputs/results`, plus a text summary |

The misclassification cost used throughout is *false alarms + 5 × missed attacks*, a teaching assumption from the
module's alert-classification lab.

## Run it

**Google Colab (recommended):** click the badge above, then *Runtime → Run all*. Cell 2 downloads the dataset from
this repository. The notebook takes about 5 to 10 minutes on a free CPU.

**Locally:** `pip install -r requirements.txt`, then open `IDS2025_AI_NIDS.ipynb` in Jupyter and run all cells.

## Repository layout

```
IDS2025_AI_NIDS.ipynb        the practical investigation (run top to bottom)
data/IDS2025.csv.gz          dataset, 91,830 flows (lossless copy of the original Excel file)
data/README.md               source, licence, checksums and label meanings
data/convert_xlsx_to_csv.py  how the CSV was produced from the original, with checks
outputs/figures/             14 figures written by the notebook
outputs/results/             12 result tables and summary.txt written by the notebook
requirements.txt             library versions for running locally
```

## Main findings

| Test | Result |
| --- | --- |
| Random Forest on the 25% test set | recall 99.94%, false-positive rate 4.24% (10 attacks missed, 277 false alarms) |
| Same model, attack family removed from training | recall on that family falls to between 0% and 42% |
| Isolation Forest (no labels) | recall 22.7% at a 5.3% false-positive rate; catches unseen DoS and Infiltration |
| Precision if only 1% of flows were attacks | 19%: about four of every five alerts would be false |
| 75% of botnet training labels poisoned | botnet recall 99.6% → 38.0%, while overall recall only drops 99.9% → 98.2% |

Figures are from the author's run (Python 3.13, scikit-learn 1.9.1). Other library versions can change the last
decimal place.

## Data and licence

IDS2025 by Panigrahi and Borah (2025), [doi:10.17632/pkskt3fv3v.1](https://doi.org/10.17632/pkskt3fv3v.1),
licensed under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). It is a relabelled, rebalanced version of
CICIDS2017 (Sharafaldin et al., 2018), so the underlying traffic was captured in 2017. See `data/README.md`.
