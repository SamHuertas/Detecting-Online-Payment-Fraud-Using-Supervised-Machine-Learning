# Detecting Online Payment Fraud Using Supervised Machine Learning

Code for the undergraduate paper by Sam Alexis G. Huertas. It compares logistic regression, a decision tree and a random forest at spotting fraud in the PaySim online-payment dataset. The main metric is AUPRC. SMOTE (1:10) is applied to training rows only, and the split is by time, so the models are tested on days they never saw.

## Notebooks

Four notebooks, `01_data_ingestion` to `04_results`. Run them in order. Each one is self-contained.

## Run on Google Colab

1. Unzip and upload the `fraud_study` folder to **My Drive**, so the path is `MyDrive/fraud_study`.
2. Download `archive.zip` from the [Kaggle dataset](https://www.kaggle.com/datasets/jainilcoder/online-payment-fraud-detection) and put it in `fraud_study/data/`.
3. In Drive, right-click a notebook, then choose **Open with → Google Colaboratory**.
4. Run all cells (**Runtime → Run all**). Do notebooks 01, 02, 03, 04 in that order.

Everything is saved to Drive, so a disconnected session loses nothing. If notebook 03 stops, run it again and it skips the models it already finished. If you used a different folder name, change `PROJECT_DIR` in the first cell of each notebook.

## Run locally

```
pip install -r requirements.txt
jupyter notebook
```

Put `archive.zip` in a `data/` folder next to the notebooks, then run 01 to 04 in order.

## Outputs

Saved in `outputs/`: result tables (`.csv`, `.json`) and the four paper figures (`figures/fig1-4`, PNG).

## Data

The PaySim dataset (6,362,620 transactions, 0.13% fraud) from the Kaggle upload by jainilcoder. Notebook 01 stops if the file's checksum does not match the original release.

## Versions

Python 3.12, scikit-learn 1.9.1, imbalanced-learn 0.14.2, pandas 3.0.5, numpy 2.5.3. Other versions may change the last decimal places but should not change any conclusion.
