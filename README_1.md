# Predicting 90-day mortality in heart failure patients

Code for our exam project in Frontiers of Digital Healthcare at Copenhagen Business School (KAN-CIHCO1602U, Fall 2026).

By Frida Helene Nielsen and Valerio Gatti

We predict which heart failure patients die within 90 days, and look at how much is lost when a model has less information to work with. We compare a full model with two reduced ones, which use fewer variables:

- **Full:** patient history, blood tests and ejection fraction (11 variables)
- **No-echo:** the same, but without ejection fraction, which requires an echocardiogram (10 variables)
- **No-tests:** only age, sex, smoking, diabetes and high blood pressure (5 variables)

Each set is used with logistic regression and random forest, and ranking patients by age is the baseline. The results are discussed in the paper.

## Files

- `heart_failure_models.ipynb`: the whole analysis, with all outputs
- `requirements.txt`: the Python packages it uses

## Running the notebook

The easiest way is Google Colab: open the notebook there and choose Runtime > Run all. It takes about 10 minutes, mostly for training the models.

To run it on your own computer:

```
pip install -r requirements.txt
jupyter notebook heart_failure_models.ipynb
```

The data is downloaded automatically, so there is no file to add. Tables and figures are saved in a `results` folder.

## Data

[Heart Failure Clinical Records](https://doi.org/10.24432/C5Z89R) from the UCI Machine Learning Repository (CC BY 4.0). It contains 299 patients from two hospitals in Faisalabad, Pakistan, collected in 2015 by Ahmad et al. (2017).
