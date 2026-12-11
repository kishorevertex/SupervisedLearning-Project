@'
# Credit Card Fraud Detection

Supervised learning workflow for detecting fraudulent credit card transactions in `Creditcard_100k.ipynb`.

## Dataset
Large CSV files are excluded from Git. Download the Kaggle Credit Card Fraud Detection dataset (`mlg-ulb/creditcardfraud`), place `creditcard.csv` in the project root, and generate any `creditcard_100k.csv` subset locally if your notebook expects it.

## Setup
```bash
python -m venv .venv
.venv\Scripts\activate
pip install -r requirements.txt
```

## Run
Open `Creditcard_100k.ipynb` in VS Code or Jupyter and run cells top to bottom.

## Notes
- Class imbalance makes accuracy misleading; focus on precision, recall, F1, and PR-AUC.
- Fit scalers and resampling (such as SMOTE) on the training split only to avoid data leakage.
'@ | Set-Content -Encoding utf8 README.md
