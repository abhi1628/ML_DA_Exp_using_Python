# ML_DA_Exp_using_Python

Lab experiments in Machine Learning (ML) and Data Analytics (DA) for the B.Tech CSE
syllabus of RGPV (Rajiv Gandhi Proudyogiki Vishwavidyalaya), written in Python as
Jupyter notebooks. Each experiment has its own heading with the aim as given in the lab
list, followed by the code and its saved output, so the notebooks can be read on GitHub
without running anything.

| Notebook | Semester | Subject | Experiments | Run online |
|---|---|---|---|---|
| [4th_SEM_ML_Experiments.ipynb](4th_SEM_ML_Experiments.ipynb) | 4th | Machine Learning | 10 | [Open in Colab](https://colab.research.google.com/github/abhi1628/ML_DA_Exp_using_Python/blob/main/4th_SEM_ML_Experiments.ipynb) |
| [6th_SEM_ML_Experiments.ipynb](6th_SEM_ML_Experiments.ipynb) | 6th | Machine Learning | 9 | [Open in Colab](https://colab.research.google.com/github/abhi1628/ML_DA_Exp_using_Python/blob/main/6th_SEM_ML_Experiments.ipynb) |
| [6th_SEM_DA_Experiments.ipynb](6th_SEM_DA_Experiments.ipynb) | 6th | Data Analytics | 8 | [Open in Colab](https://colab.research.google.com/github/abhi1628/ML_DA_Exp_using_Python/blob/main/6th_SEM_DA_Experiments.ipynb) |

## Experiments

### 4th semester, Machine Learning

| # | Experiment | Main tools |
|---|---|---|
| 1 | Descriptive statistics, correlation and a regression-based predictor on a small dataset | pandas, NumPy, SciPy |
| 2 | Generating large datasets: normal, uniform and exponential distributions, histograms and scatter plots | NumPy, Matplotlib |
| 3 | Artificial neural network trained with backpropagation on the XOR problem | TensorFlow / Keras |
| 4 | Bayes' theorem: P(absent given Friday) from P(absent and Friday) and P(Friday) | plain Python |
| 5 | k-Nearest Neighbour classifier on the Iris dataset, with a confusion matrix | scikit-learn, seaborn |
| 6 | Simple linear regression with training data read from a CSV file | scikit-learn |
| 7 | Binomial logistic regression with training data read from a CSV file | scikit-learn |
| 8 | Naive Bayes classifier on data stored as CSV, with accuracy on test samples | scikit-learn |
| 9 | ID3 decision tree written from scratch (entropy, information gain) and used to classify a new sample | NumPy |
| 10 | Predicting the class of a new point from k-means clustering with 3 centroids | scikit-learn |

### 6th semester, Machine Learning

| # | Experiment | Main tools |
|---|---|---|
| 1 | Gaussian PDF and CDF over -5 to 5, mean 0, standard deviation 1 | SciPy |
| 2 | Chi-squared PDF and CDF over 0 to 50, step 0.01, 20 degrees of freedom | SciPy |
| 3 | Keeping class proportions in an imbalanced dataset with a stratified split | scikit-learn |
| 4 | Why cross-validation needs shuffling when the samples are ordered (KFold, StratifiedKFold) | scikit-learn |
| 5 | Pipeline slicing: running only part of a pipeline | scikit-learn |
| 6 | Ensembling models with VotingClassifier | scikit-learn |
| 7 | OrdinalEncoder vs OneHotEncoder for a tree-based model: speed and accuracy | scikit-learn |
| 8 | OneHotEncoder for nominal data, OrdinalEncoder for ordinal data | scikit-learn |
| 9 | Feature selection with SelectPercentile inside a pipeline | scikit-learn |

### 6th semester, Data Analytics

| # | Experiment | Main tools |
|---|---|---|
| 1 | Bayes' theorem: P(absent given Friday) | plain Python |
| 2 | Pearson correlation between two random datasets and a test of the null hypothesis | NumPy, SciPy |
| 3 | Several ROC curves in one plot, with the AUC of each model | scikit-learn |
| 4 | Plotting a confusion matrix in one line | scikit-learn |
| 5 | ColumnTransformer: different preprocessing for different columns | scikit-learn |
| 6 | Visualising a decision tree with Matplotlib, and as text | scikit-learn |
| 7 | Changing pandas display options | pandas |
| 8 | Making a DataFrame smaller and faster with the `category` dtype | pandas |

## Running the notebooks

The quickest way is the Colab link in the table above, or the badge at the top of each
notebook. Colab already has every library used here.

To run them on your own machine (Python 3.10 or newer):

```bash
git clone https://github.com/abhi1628/ML_DA_Exp_using_Python.git
cd ML_DA_Exp_using_Python
python -m venv .venv
source .venv/bin/activate          # Windows: .venv\Scripts\activate
pip install numpy pandas scipy matplotlib seaborn scikit-learn jupyter
pip install tensorflow             # only needed for 4th sem ML, Exp 3
jupyter notebook
```

Each experiment is self-contained: run its cells from its own heading down, and it
imports what it needs. Exp 6, 7 and 8 of the 4th semester write a small CSV file
(`linear_regression_data.csv`, `logistic_regression_data.csv`, `sample_data.csv`) into
the working folder and read it back, since the lab aim asks for CSV input.

## Datasets

No data files are stored in the repository. The notebooks build small datasets in code,
use datasets bundled with scikit-learn (Iris, Diabetes), or download a CSV when the cell
runs, so those cells need an internet connection:

| Dataset | Used in | Source |
|---|---|---|
| Titanic (Kaggle training set) | 6th ML Exp 4, 5, 6, 9; 6th DA Exp 3 to 7 | [justmarkham/pandas-videos](https://github.com/justmarkham/pandas-videos/tree/master/data) |
| Alcohol consumption by country | 6th DA Exp 7, 8 | [justmarkham/pandas-videos](https://github.com/justmarkham/pandas-videos/tree/master/data) |
| Adult census income | 6th ML Exp 7 | OpenML (direct CSV link in the notebook) |

## Tested with

The cells changed in the latest update were re-run on Python 3.13 with scikit-learn 1.10
and pandas 3.1. Other outputs come from earlier Colab runs, so small numeric differences
and different warning messages between library versions are expected. See
[CHANGES.md](CHANGES.md) for what was fixed.

## License

[MIT](LICENSE), Abhishek Singh.
