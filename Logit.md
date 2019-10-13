# Logit Regressions

A logistical regression (Logit) is a statistical method for a best-fit line between a binary [0/1] outcome variable **Y** and any number of independent variables. Logit regressions follow are [logistical distribution](https://en.wikipedia.org/wiki/Logistic_distribution) and are bounded between 0 and 1. 

For more information about Logit, see [Wikipedia: Logit](https://en.wikipedia.org/wiki/Logit).

## Keep in Mind
- The beta coefficients from a logit model are maximum likelihood estimations. They are not the marginal effect, as you would see in an OLS estimation. So you cannot interpret the beta coefficient as a marginal effect of **X** on **Y**.
- To obtain the marginal effect, you need to perform a post-estimation command to discover the marginal effect. In general, you can 'eye-ball' the marginal effect by dividing the logit beta coefficient by 4.

# Implementations

## Stata

```stata
* Load auto data
sysuse auto.dta

* Logit Estimation
logit foreign mpg weight headroom trunk

* Recover the Marginal Effects (Beta Coefficient in OLS)
dydx *
```