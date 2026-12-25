# Mathematics for Machine Learning and Data Science

My notes and code from the *Mathematics for Machine Learning and Data Science* specialisation (DeepLearning.AI), rewritten from scratch in NumPy and applied to real data. Each course ends with a notebook that applies the maths to a medical problem, because that is the field I come from (radiography).

- No scikit-learn or other ML libraries. NumPy does the arithmetic, Matplotlib draws, Pillow/gzip only open files.
- Real data only (see `data/README.md`). The only simulated numbers are dice rolls in notebook 11.
- Every notebook is executed, with outputs saved, and ends with takeaways that quote what I measured, including the experiments that did not work.

Author: **Elenna Nelson Chinaemezu**

## Contents

| Course | Notebooks |
|---|---|
| [1. Linear algebra](01-linear-algebra) | Gaussian elimination, linear transformations, eigenvectors and Markov chains, PCA, **PCA on chest X-rays** |
| [2. Calculus](02-calculus) | derivatives and optimisation, gradient descent, two-layer network and backprop, **diabetes risk score** |
| [3. Probability and statistics](03-probability-and-statistics) | naive Bayes spam filter, distributions and the CLT, **Bayes' theorem for diagnostic tests** |

The weeks that were not in my copy of the course files (Course 1 week 1, Course 2 week 4, Course 3 weeks 3 and 4) are not covered.

## Run it

```bash
git clone https://github.com/NelsonElenna/mathematics-for-machine-learning-and-data-science.git
cd mathematics-for-machine-learning-and-data-science
pip install -r requirements.txt
jupyter lab
```

Run each notebook from inside its own folder. The first run downloads the data it needs.

## Medical results: how to read them

The medical notebooks (05, 09, 12) are small experiments on public datasets: patient-level cross-validation where patients have several images, confidence intervals, and shortcut checks. They are practice with the maths, not clinical evidence, and nothing here is a diagnostic tool. A notable finding is in notebook 12: sex, age group and X-ray view alone (no pixels) give an AUC close to the pixel-based model of notebook 05.

## Files

- `data_utils.py`: cached downloads
- `chest_xray_data.py`, `cxr_eval.py`: loader and evaluation helpers (AUC, patient-level folds, bootstrap, logistic regression) for the chest X-ray notebooks

## Credits

Course material by DeepLearning.AI; this repository is my own implementation and notes. Datasets belong to their authors (see `data/README.md`). Code is MIT licensed.
