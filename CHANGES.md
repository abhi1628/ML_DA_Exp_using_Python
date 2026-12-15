# Changes

Review of all three notebooks (December 2026). The layout and file names are unchanged.
Fixes were kept as small as possible; every changed code cell was re-run and its saved
output replaced (Python 3.13, scikit-learn 1.10, pandas 3.1).

## 4th_SEM_ML_Experiments.ipynb

| Exp | Problem | Fix |
|---|---|---|
| Header | The "Open in Colab" badge pointed to `abhi1628/ML_Exp_Using_Python`, a repository that is not this one, so the badge opened the wrong notebook or a 404. | Badge now points to `abhi1628/ML_DA_Exp_using_Python`. |
| 4 | Heading typo "Baye's theorem". | "Bayes' theorem". |
| 6 | The aim is *simple* linear regression (one input), but the model was trained on both `Feature1` and `Feature2`, which is multiple regression. | Model uses `Feature1` only. New output: coefficient 0.878, intercept 0.256, MSE 0.0057. |
| 7 | Typo in the data: `Feature2` follows 1.1, 2.2, ... 9.9 and then jumps to 10.0 instead of 11.0. | Last value set to 11.0. |
| 8 | Heading typo "classifier,considering". | Space added. |
| 9 | The ID3 code computed information gain over every column of `data`, including the class column, and indexed `features` with a column number, so it only worked by luck on this dataset (a different dataset raised `IndexError` or picked the label as the best feature). Removed features were never excluded from later splits, and the "unseen value" fallback in `predict` returned `None` because internal nodes had no label. | `data` now holds only the feature columns; gain is computed over the remaining features only; each internal node stores its majority label for the fallback. Same tree and prediction as before, now also tested on a second sample. |
| 10 | `KMeans` without `n_init` printed a `FutureWarning` on newer scikit-learn. | `n_init=10` set explicitly (same behaviour as before). Same clusters and prediction. |

## 6th_SEM_ML_Experiments.ipynb

| Exp | Problem | Fix |
|---|---|---|
| 4 | The aim is to *show* that ordered samples need shuffling in cross-validation, but the code only ran shuffled CV, so nothing was demonstrated. | Added one markdown and one code cell: on Titanic rows sorted by `Survived`, unshuffled `KFold` gives fold accuracies of 0.749, 0.815, 0.646, 0.225, 0.084, while shuffled `KFold` gives 0.665 to 0.719. |
| 8 | `OneHotEncoder(sparse=False)` raises `TypeError` on scikit-learn 1.4 and newer (the argument was renamed). | `OneHotEncoder(sparse_output=False)`. |
| 4, 5, 6, 9 | Data loaded from the `http://bit.ly/kaggletrain` short link (plain HTTP, and short links are blocked on some college and office networks). | Replaced with the direct HTTPS link the short link points to (same file). |

## 6th_SEM_DA_Experiments.ipynb

| Exp | Problem | Fix |
|---|---|---|
| 1 | Heading typo "Baye's theorem". | "Bayes' theorem". |
| 2 | Heading typos "datsets", "Correlaion". The code printed "Accept the Null Hypothesis" when p > alpha; a significance test can only *fail to reject* the null hypothesis. The p-value was not shown. | Typos fixed; prints the correlation (0.888) and the p-value, and the messages now read "Reject" / "Fail to reject". |
| 3 | `from sklearn.metrics import plot_roc_curve` raises `ImportError` on scikit-learn 1.2 and newer (function removed). | `RocCurveDisplay.from_estimator(...)`. `random_state=0` added to the tree and forest so the AUCs repeat (LR 0.70, DT 0.67, RF 0.72). |
| 4 | `plot_confusion_matrix` was removed in scikit-learn 1.2 (`ImportError`). | `ConfusionMatrixDisplay.from_estimator(...)`. Same matrix as before. |
| 8 | The first cell failed with `NameError: name 'pd' is not defined` (it was run in a fresh session), so no output was saved for the whole experiment. | Added `import pandas as pd` and re-ran the experiment; outputs now show memory for `continent` dropping from 10,788 to 536 bytes. |
| 3 to 8 | `bit.ly` short links for the Titanic and drinks datasets. | Replaced with the direct HTTPS links. |

## README.md

Rewritten: the old README mentioned only the 6th semester. The new one lists every
experiment in all three notebooks, Colab links, setup steps, the datasets used and the
library versions the fixes were tested with.

## Not changed (worth knowing)

- **6th ML, Exp 7** downloads the Adult census CSV from openml.org. It could not be
  re-run during this review (the host was not reachable from the test machine), so its
  saved output is unchanged. If the link ever stops working, `sklearn.datasets.fetch_openml("adult", version=2, as_frame=True).frame` gives the same columns.
- **4th ML, Exp 3** needs TensorFlow and was not re-run. `input_dim=` still works on
  Keras 3 but prints a warning there.
- **4th ML, Exp 8** tests on three rows that also appear in the training data, so the
  1.0 accuracy is training accuracy. Using unseen test rows would give a fairer score.
- **6th ML, Exp 5 and 6** use `LogisticRegression(solver='liblinear')`. scikit-learn 1.10
  prints a deprecation warning for `liblinear` (it is due for removal in 1.12). It runs
  fine today.
