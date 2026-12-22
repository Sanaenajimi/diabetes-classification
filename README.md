# Diabetes classification · Comparing five models

How does a logistic regression baseline compare with nearest neighbors, decision trees, random forests and support vector machines on the same binary outcome?

**9,538 rows · 80/20 split · Python and scikit-learn**

## Reading the result

The saved random forest confusion matrix contains 3 errors across 1,908 held-out examples. This unusually high score warrants a closer look at how the label was constructed and whether predictors such as medication use could reveal the outcome. The notebook also explores multicollinearity and five-fold validation for logistic regression.

This is an educational classification exercise. Clinical validity has not been established.

[Open notebook](Diabetes_Analysis.ipynb) · [Inspect CSV](diabetes_dataset.csv) · [More projects](https://github.com/Sanaenajimi/Sanaenajimi.github.io)

## Run locally

Keep the notebook and CSV together. From the repository root, run:

```bash
python -m pip install jupyterlab pandas numpy matplotlib statsmodels scikit-learn seaborn
python -m jupyter lab Diabetes_Analysis.ipynb
```

The train/test split uses random seed 42. Results above refer to the saved notebook outputs.
