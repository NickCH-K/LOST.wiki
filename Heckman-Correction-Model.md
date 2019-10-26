# Heckman Correction Model

The Heckman correction for sample selection is a method designed to be used in cases where the model can only be run on a subsample of the data that is not randomly selected. For example, a regression using **Wage** to predict **Hours Worked** cannot include people who don't work, since we don't observe their wage. The Heckman model views this sample selection process as a form of omitted variable bias. So, it (1) explicitly models the process of selecting into the sample, (2) transforms the predicted probability of being in the sample, and (3) adds a correction term to the model.

For more information, see [Wikipedia: Heckman correction](https://en.wikipedia.org/wiki/Heckman_correction).

## Keep in Mind

- Conceptually, the Heckman model uses the regression covariates to predict selection, transforms the prediction, and then includes that transformation in the model. If there are no variables in the selection model that are excluded from the regression model, then the Heckman model is perfectly collinear, and is only statistically identified because the transformation is nonlinear (you may have heard the phrase "identified by nonlinearity" or "identified by the normality assumption"). That's not ideal! You want to find an exclusion restriction - a variable that predicts selection, but does not belong in the final regression model - to avoid this collinearity.

## Also Consider

- There are many ways to estimate a Heckman model. Maximum likelihood approaches generally have better statistical properties, but two-stage models are computationally simpler. Often you can look in the options of your Heckman estimator command to select an estimation method.
- If your goal is to estimate the effect of a binary treatment by modeling selection into treatment, consider a [[Treatment Effect Model]], or an [[Endogenous Switching Model]] which also allows predictors to work differently in different settings.
- Standard Heckman models rely heavily on assumptions about the normality of error terms. You may want to consider [[Nonparametric Sample Selection Models]].

# Implementations

## R

```identifier for language type, see this page: https://github.com/jmm/gfm-lang-ids/wiki/GitHub-Flavored-Markdown-%28GFM%29-language-IDs
Commented code demonstrating the technique
```