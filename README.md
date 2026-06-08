# ACFA7003 Master Project — Artifact Submission

## Project Title
**Defending Against Data Poisoning in Machine Learning-Based Intrusion Detection Systems: A Comparative Evaluation of Anomaly Detection Defences and a Hybrid Majority-Voting Ensemble**

## Student Details
- **Name:** Md Mahfuzur Rahman
- **Student ID:** 2431582
- **Programme:** MSc Cyber Security and Digital Forensics
- **Module:** ACFA7003 — Master Project
- **Supervisor:** Dr. Anum Paracha
- **University:** University of Wales Trinity Saint David (UWTSD), London Campus

---

## 1. Project Description
This project investigates how **label flipping data poisoning** degrades a machine learning-based Intrusion Detection System (IDS), and evaluates anomaly-detection defences that aim to restore robustness. A clean Random Forest IDS is trained, its training labels are poisoned at increasing rates, and four defences are compared by sanitising the poisoned data before retraining. The work foregrounds the **False Negative Rate (FNR)** — the proportion of real attacks missed — as the most security-relevant metric.

## 2. Final Experiment Scope
- **Main dataset:** CICIDS-2017 **DDoS** subset (50,000-record subset, `random_state=42`)
- **Supplementary dataset:** UNSW-NB15 (50,000-record subset)
- **Main classifier:** Random Forest
- **Exploratory classifier:** Multilayer Perceptron (MLP) — *exploratory / future work only*
- **Attack:** Label flipping
- **Poisoning rates:** 5%, 10%, 20%
- **Defences:** Isolation Forest, One-Class SVM, Local Outlier Factor (LOF), and a proposed **Hybrid Ensemble**
- **Hybrid method:** 2-of-3 majority voting (a sample is kept only if at least two of the three detectors classify it as clean)
- **Evaluation metrics:** Accuracy, Precision, Recall, F1-Score, False Negative Rate (FNR)
- **Future work only (not implemented):** outlier injection attacks, backdoor attacks

> **Scope note (honest framing):** CICIDS-2017 DDoS is the **main** experiment. UNSW-NB15 is **supplementary** corroboration only. The MLP is an **exploratory** extension, not a main contribution.

## 3. Dataset Links
The raw datasets are **not uploaded directly** in this package because they are large; they are publicly available at the links below (also in `dataset_links.txt`):
- **UNSW-NB15:** https://www.kaggle.com/datasets/dhoogla/unswnb15
- **CICIDS-2017 (project copy):** https://drive.google.com/drive/folders/1jHuNkUhN3_LlUiBGuZBc2ft2LKRvRiro
- CICIDS-2017 official source: https://www.unb.ca/cic/datasets/ids-2017.html
- UNSW-NB15 official source: https://research.unsw.edu.au/projects/unsw-nb15-dataset

The main experiment uses the CICIDS-2017 DDoS capture file: `Friday-WorkingHours-Afternoon-DDos.pcap_ISCX.csv`.

## 4. Codebase (GitHub)
Full codebase: **https://github.com/Mahfuz2431582/msc_research**

## 5. How to Run
1. Open `notebooks/msc_final.ipynb` in **Google Colab** (recommended) or Jupyter.
2. Download the CICIDS-2017 DDoS CSV from the dataset link and place it in your
   Google Drive (or local path). For the supplementary experiment, download UNSW-NB15.
3. In the data-loading cell, set the path to your copy of the dataset file.
4. **Run all cells in order.** The notebook will:
   - load and preprocess the data (remove infinite/missing values, convert labels to binary, scale features, 80/20 stratified split);
   - train the clean Random Forest baseline;
   - apply label flipping at 5%, 10%, 20%;
   - apply Isolation Forest, LOF, One-Class SVM, and the Hybrid Ensemble;
   - evaluate all configurations and print result tables;
   - generate comparison figures and export result CSVs.
5. A clean, standalone script version of the CICIDS-2017 pipeline is provided in
   `code/cicids_experiment.py`.

## 6. Required Python Libraries
See `requirements.txt`. Core dependencies:
- pandas, numpy — data handling
- scikit-learn — Random Forest, Isolation Forest, LOF, One-Class SVM, **MLPClassifier**, preprocessing, metrics
- matplotlib — figures
- jupyter — to run the notebook

> **Note:** the MLP uses scikit-learn's `MLPClassifier`. TensorFlow/Keras is **not** required and is not used.

Install with:
```
pip install -r requirements.txt
```

## 7. Main Outputs / Results
- `results/cicids2017_main_results.csv` — **main experiment** (baseline + all four defences at 5/10/20%).
- `results/unsw_nb15_supplementary_results.csv` — supplementary UNSW-NB15 results.
- `results/mlp_exploratory_results.csv` — exploratory MLP results (UNSW, 10% only).
- `figures/` — accuracy, F1, FNR, and combined comparison graphs; the Hybrid Ensemble architecture; and the data-flow diagram.

**Summary of findings (CICIDS-2017 DDoS):** the clean baseline is near-perfect because DDoS and benign traffic are highly separable on this subset. Label flipping degrades all defences, most severely at 20%. **LOF is the most robust defence at higher poisoning levels** (lowest FNR at 10% and 20%); **Isolation Forest is the most vulnerable at 20%**. **The Hybrid Ensemble provides stable and competitive performance across poisoning rates** (best at 5%), rather than being uniformly superior to the best individual detector.

## 8. Ethics Note
This is a secondary-data, offline computational study. It uses only public benchmark datasets and computer-generated network-log files. It involves **no human participants** and **no personal data**. **All attacks are simulated offline against the researcher's own models; no live system or third-party network was attacked.** The work is defensive and educational in purpose and is assessed as low-risk. The approved ethics form is provided in the `ethics/` folder (see submission instructions).

## 9. Reproducibility Note
All random operations use a fixed seed (**`random_state = 42`**, and `np.random.seed(42)` before the label-flipping selection), making the subset sampling, poisoning, and model training reproducible. The submitted notebook and exported result CSVs allow the reported figures to be reproduced.

> The reported numbers were produced by the runs recorded in `notebooks/msc_final.ipynb`. Re-running reproduces the same pipeline; keep the notebook as the auditable source.

## 10. Contact
- **Md Mahfuzur Rahman** — Student ID **2431582**
- MSc Cyber Security and Digital Forensics, UWTSD London Campus
