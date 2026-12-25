# Data

Most data is downloaded automatically (and cached in `data/cache/`, which is ignored by git) the first time a notebook needs it, using `data_utils.py`.

| Data | Where it comes from | Used in |
|---|---|---|
| Advertising (TV, radio, newspaper vs sales) | *An Introduction to Statistical Learning* (James et al.), public CSV copy | 01, 07 |
| MNIST handwritten digits | LeCun et al. | 04 |
| COVID-19 chest X-rays (128 x 128 greyscale copies) and metadata | Cohen et al., 2020, `ieee8023/covid-chestxray-dataset` (each image has its own licence, see the metadata) | 02, 05, 12 |
| Pima Indians Diabetes | UCI Machine Learning Repository (Smith et al., 1988), public CSV copy | 06, 08, 09, 11, 12 |
| SMS Spam Collection | Almeida et al., 2011, UCI, public copy | 10 |
| Shakespeare's Sonnets (`shakespeare_sonnets.txt`, this folder) | public domain | 03 |

The only simulated numbers in the repo are the random dice rolls in notebook 11, used to check an exact calculation.
