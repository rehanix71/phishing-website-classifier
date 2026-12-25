# Phishing Website Classifier

Comparing Logistic Regression, KNN, a Decision Tree and a neural network (ANN) for detecting phishing websites.

This was my project for a university Artificial Intelligence course.

## Problem

Phishing websites copy real websites to steal passwords and other private data. This project predicts whether a website is **phishing** or **legitimate** from 30 features, such as its SSL certificate state and its links. It trains four models on the same data and checks which one works best.

## Dataset

- **Name:** Phishing Websites, UCI Machine Learning Repository (id 327)
- **Link:** https://archive.ics.uci.edu/dataset/327/phishing+websites
- **License:** [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)
- **Citation:** Mohammad, R. & McCluskey, L. (2012). Phishing Websites. UCI Machine Learning Repository. https://doi.org/10.24432/C51W2X
- **Size:** 11055 rows, 30 features and 1 target column, with no missing values
- **Values:** every feature is -1, 0 or 1

The dataset is not stored in this repository. The notebook downloads it from UCI.

## Steps

1. **Remove duplicates.** 5206 duplicate rows were removed, which left 5849 rows. This stops the same row from being in both the training and test sets.
2. **Remove conflicting rows.** 128 rows had the same features but a different label. They were removed, which left 5721 rows (2955 phishing and 2766 legitimate).
3. **Stratified split.** 80% for training (4576 rows) and 20% for testing (1145 rows), with nearly the same class ratio in both.
4. **Baseline.** A simple model that always predicts the most common class.
5. **Four models.** Logistic Regression, KNN, ANN (`MLPClassifier` with 32 and 16 neurons) and Decision Tree.
6. **5-fold cross-validation.** Used on the training data only, to choose K for KNN and the depth of the tree, and to compare the models.
7. **Tuning.** `GridSearchCV` for Logistic Regression, KNN and the ANN.
8. **ROC curves and AUC.** Used to compare how well the models rank websites by phishing probability.

The notebook ends with a small demo that classifies a website and prints the questions the Decision Tree asked.

## Results

Phishing is the positive class. Accuracy, precision, recall, F1 and ROC-AUC are from the test set. CV F1 is the mean ± standard deviation over 5 folds of the training data.

| Model | Accuracy | Precision | Recall | F1 | CV F1 | ROC-AUC |
|---|---|---|---|---|---|---|
| Baseline (majority class) | 0.516 | 0.516 | 1.000 | 0.681 | – | – |
| Logistic Regression | 0.913 | 0.918 | 0.912 | 0.915 | 0.936 ± 0.003 | 0.977 |
| KNN (K = 3) | 0.928 | 0.921 | 0.941 | 0.931 | 0.932 ± 0.004 | 0.967 |
| ANN (32-16) | 0.924 | 0.921 | 0.932 | 0.927 | 0.936 ± 0.006 | **0.983** |
| **Decision Tree (no depth limit)** | **0.945** | **0.946** | **0.948** | **0.947** | **0.944 ± 0.009** | 0.945 |

Bold numbers are the best among the four models.

### After tuning

| Model | Best settings | Best CV F1 | Test accuracy | Test precision | Test recall | Test F1 |
|---|---|---|---|---|---|---|
| Logistic Regression | C = 0.1 | 0.938 | 0.915 | 0.919 | 0.917 | 0.918 |
| KNN | K = 9, distance weights | 0.934 | 0.926 | 0.913 | 0.946 | 0.929 |
| ANN | layers (64, 32), alpha = 0.001 | 0.943 | 0.919 | 0.931 | 0.910 | 0.920 |

### What the results show

- The **Decision Tree** had the best F1 on the test set and in cross-validation. It was the best model in 4 of the 5 folds.
- The Decision Tree also had the lowest ROC-AUC. The **ANN** had the highest, so it is a better choice when ranked probabilities are needed.
- Tuning made only small changes. On the test set, F1 went up slightly for Logistic Regression and down for KNN and the ANN.
- `sslfinal_state` (the SSL certificate state) was the most important feature for the Decision Tree, with an importance of 0.606.

### Limitations

- The dataset is old, so newer phishing websites may look different.
- The Decision Tree has no depth limit (depth 21, 328 leaves), so it may overfit.

## How to run

You need Python 3 and an internet connection, because the notebook downloads the dataset.

1. Download or clone this repository and open a terminal in its folder.
2. Create and activate a virtual environment:

   ```bash
   python3 -m venv .venv
   source .venv/bin/activate
   ```

   On Windows, activate it with `.venv\Scripts\activate`.

3. Install the libraries and Jupyter:

   ```bash
   pip install -r requirements.txt notebook
   ```

4. Open the notebook and run all cells from top to bottom:

   ```bash
   jupyter notebook notebooks/phishing_website_classifier.ipynb
   ```

Your numbers may be slightly different with other library versions.

## Project structure

```text
.
├── notebooks/
│   └── phishing_website_classifier.ipynb
├── .gitignore
├── LICENSE
├── README.md
└── requirements.txt
```

## Author

Muhammad Rehan Hanif

Explanations in the notebook were drafted with AI assistance; the code and results are my own.

## License

The code is released under the [MIT License](LICENSE). The dataset has its own license, CC BY 4.0.
