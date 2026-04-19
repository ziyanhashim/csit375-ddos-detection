# AI-Powered DDoS Detection and Mitigation

Group project for **CSIT375 — AI for Cybersecurity** (University of Wollongong in Dubai, Nov 2025).

A binary classifier that distinguishes DDoS attack traffic from benign network flows on the [CICDDoS2019](https://www.unb.ca/cic/datasets/ddos-2019.html) dataset, paired with a probability-thresholded mitigation policy modelled on real-world IPS behaviour.

## Overview

- **Dataset:** CICDDoS2019 — ~431K network flows, 80 features, 17 attack categories (SYN, UDP, DNS, LDAP, MSSQL, NetBIOS, SNMP floods, etc.) plus benign traffic, collapsed to a binary label.
- **Models:** Random Forest (250 trees, balanced class weights) and an MLP neural network (128 → 64 hidden layers).
- **Mitigation policy:** flows are routed by predicted attack probability — `≥ 0.90` block, `0.60–0.89` rate-limit, `< 0.60` allow.

## Results

| Model              | Accuracy | Precision | Recall  | F1     | ROC-AUC |
| ------------------ | -------- | --------- | ------- | ------ | ------- |
| Random Forest      | 0.9996   | 0.9999    | 0.9996  | 0.9998 | 0.9999  |
| MLP Neural Network | 0.9988   | 0.9993    | 0.9992  | 0.9993 | 0.9999  |

Evaluated on a stratified 80/20 split of the cleaned dataset.

## Repository contents

- `ddos_detection.ipynb` — full pipeline: preprocessing, training, evaluation, mitigation logic.
- `report.docx` — written project report.

## Running the notebook

```bash
pip install pandas numpy scikit-learn matplotlib seaborn jupyter
jupyter notebook ddos_detection.ipynb
```

The CICDDoS2019 CSV (`cicddos2019_dataset.csv`) is not included — download it from the [CIC dataset page](https://www.unb.ca/cic/datasets/ddos-2019.html) and place it in the project root.

## Team

- Ziyan Hashim
- Ahmad Alkakuri
- Layan Assaf
