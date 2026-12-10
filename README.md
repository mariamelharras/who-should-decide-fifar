# Who should decide? Human-AI decision allocation on the FiFAR benchmark

This repository contains the code of the empirical study in El Harras et al. (under review). It compares three decision modes on bank account opening fraud alerts (AI alone, human alone, and human + AI) and tests hypotheses H1a to H6.

## Data
The data are not included in this repository. They are publicly available from their original sources:
- **FiFAR** (Alves et al., 2025): https://springernature.figshare.com/articles/dataset/Financial_Fraud_Alert_Review_Dataset/28351172
- **OpenL2D** framework, used to generate the synthetic analysts: https://github.com/feedzai/openl2d
- **Bank Account Fraud (BAF)** base dataset (Jesus et al., 2022): https://github.com/feedzai/bank-account-fraud

The synthetic analysts used in this study were generated with the official OpenL2D code and the software versions listed below.

## How to run
1. Generate the FiFAR data with OpenL2D and place the resulting folder (with `alert_data/` and `synthetic_experts/`) in your Google Drive.
2. Open `decision_modes_fifar.ipynb` in Google Colab.
3. Edit the paths in the first cell if needed, then run all cells.

Months 3 to 6 are used for training and month 7 for testing. Nothing is tuned on month 7.

## Software
Python 3.13, pandas 2.2.3, NumPy 2.4.6, scikit-learn 1.6.1, LightGBM 4.6.0 (Google Colab). Results may differ slightly with other versions, because the synthetic analysts and models depend on library versions.

## Citation
El Harras, M., et al. Who should decide? A framework for human-AI decision allocation in banking fraud and its empirical evaluation on the FiFAR benchmark. *Advances in Human-Computer Interaction* (under review).

## References
Alves, J. V., et al. (2025). A benchmarking framework and dataset for learning to defer in human-AI decision-making. *Scientific Data*, 12, 506.

Jesus, S., et al. (2022). Turning the tables: Biased, imbalanced, dynamic tabular datasets for ML evaluation. *Advances in Neural Information Processing Systems*, 35.
