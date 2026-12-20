# Multiclass Intrusion Detection for 5G-Enabled IoMT Networks

**A Comparative Machine Learning Evaluation on WUSTL-HDRL-2024**

This repository holds the code, figures and result tables for our IEEE-style research paper. We compare five scikit-learn pipelines for detecting four attack types (DDoS, MiTM, ransomware and buffer overflow) in 5G Internet of Medical Things (IoMT) traffic, using careful leakage control and class weighting for the rare attacks. We also add AES-256-GCM protection for the data, the trained model and the security alerts.

## Repository layout

```
.
├── Enhanced_Research_Notebook.ipynb   # full experiment, saved with outputs
├── figures/                           # every figure, as vector PDF and 600 dpi PNG
├── tables/                            # every result table as CSV (Tables A to J)
├── requirements.txt                   # library versions used for the reported results
├── .gitignore                         # keeps the key, encrypted files and the dataset out of git
└── README.md
```

## Dataset

The study uses **WUSTL-HDRL-2024**, released by Washington University in St. Louis. It has 145,123 flows and 77 columns: network flow statistics joined with host measurements. There are five classes: normal, DDoS, MiTM, ransomware and buffer overflow.

The CSV (about 78 MB) is **not included** in this repository. Download `wustl_hdrl_2024.csv` from the official page and place it next to the notebook:

https://www.cse.wustl.edu/~jain/hdrl/index.html

Please cite the dataset authors if you use it.

## How to run

### Google Colab

1. Open `Enhanced_Research_Notebook.ipynb` in Colab (**File → Upload notebook**, or **File → Open notebook → GitHub** and paste this repository's URL).
2. Upload `wustl_hdrl_2024.csv` with the **Files** panel on the left, so it sits in `/content/` next to the notebook. If you keep it in Google Drive instead, mount Drive and set `CSV_PATH` in Section 2 to its path.
3. Install the pinned versions, so that your numbers match the paper. Add this as the first cell:
   ```python
   !pip install -q numpy==2.5.5 pandas==2.3.3 scikit-learn==1.10.0 matplotlib==3.11.2 seaborn==0.13.2 cryptography
   ```
   Then choose **Runtime → Restart session**.
4. Choose **Runtime → Run all**. A full run takes a few minutes on a CPU, and the learning curve is the slowest cell. The notebook creates `figures/` and `tables/` by itself.

### Locally

```bash
python -m venv .venv && source .venv/bin/activate
pip install -r requirements.txt
jupyter notebook Enhanced_Research_Notebook.ipynb   # then Kernel → Restart & Run All
```

> **Security note:** the first run creates a secret key, `aes_key.bin`, plus encrypted files (`*.enc`). They are listed in `.gitignore`. Never commit or share the key.

## Method in brief

1. **Load.** The raw CSV is encrypted with AES-256-GCM and decrypted in memory.
2. **Clean.** Text is trimmed, class names are lower-cased, and infinite values become missing.
3. **Control leakage.** We remove 10 columns: the label copy, IP and MAC addresses, the IMEI, the time and counter columns, and the source port.
4. **Engineer features.** We add 11 features (flow ratios, rates, flag and direction indicators), giving 75 features: 38 on the network side and 37 on the host side.
5. **Split.** A stratified 80/20 split with seed 42 gives 116,098 training flows and 29,025 test flows.
6. **Train.** Each pipeline runs median imputation, then standard scaling, then the model. The models are:
   - a baseline that always predicts the majority class
   - logistic regression
   - a decision tree with depth 15
   - a random forest with 100 trees
   - histogram gradient boosting

   All models except the baseline use balanced class weights.
7. **Evaluate.** We report:
   - accuracy and macro precision, recall and F1
   - MCC and balanced accuracy
   - ROC and precision-recall curves
   - per-class Wilson confidence intervals
   - a learning curve and permutation importance
   - a network-only ablation
   - noise and unseen-attack robustness tests
   - false alarm and missed-attack rates
8. **Respond.** Each prediction maps to a response playbook. Predictions with confidence below 0.60 go to an analyst. The model and the alerts are stored encrypted.

## Main results (test split, 29,025 flows)

| Model | Accuracy | Macro precision | Macro recall | Macro F1 | MCC |
|---|---|---|---|---|---|
| **Gradient Boosting (selected)** | 0.9983 | 0.8289 | 0.8644 | **0.8457** | 0.9891 |
| Random Forest | 0.9992 | 0.9852 | 0.8238 | 0.8399 | 0.9947 |
| Decision Tree | 0.9972 | 0.7955 | 0.8412 | 0.8115 | 0.9826 |
| Logistic Regression | 0.9305 | 0.4841 | 0.8666 | 0.5295 | 0.7191 |
| Baseline (majority class) | 0.9157 | 0.1831 | 0.2000 | 0.1912 | 0.0000 |

What these results show:

- **By class.** DDoS, MiTM and ransomware are detected well. Buffer overflow is the weak class (F1 0.34), because there are only 14 test flows.
- **Attack versus normal.** The false alarm rate is 0.13 % and the missed-attack rate is 0.33 %.
- **Ablation.** Using only the network-side features keeps performance: random forest macro F1 goes from 0.8399 to 0.8474.
- **Limitations.**
  - Gaussian noise of 5 % lowers macro F1 to 0.54.
  - An attack type not seen in training is mostly missed: 5 of 14 flows flagged.
  - Results come from one dataset with a random split.

The numbers come from a run with the versions in `requirements.txt`. Other scikit-learn versions may give slightly different scores, mainly through gradient-boosting early stopping.

## Citation

If you use this code, please cite the paper (citation details will be added after publication) and the WUSTL-HDRL-2024 dataset.

## License

Add a license of your choice here (for example MIT) before making the repository public.
