# Fixed Effects in Linear Regression

Fixed effects is a statistical regression model in which the intercept of the regression model is allowed to vary freely across individuals or groups. It is often applied to panel data in order to control for any individual-specific attributes that do not vary across time.

For more information, see [Wikipedia: Fixed Effects Model](https://en.wikipedia.org/wiki/Fixed_effects_model).

## Keep in Mind

- To use individual-level fixed effects, you must observe the same person multiple times (panel data).
- In a linear regression context, fixed effects regression is relatively straightforward, and can be thought of as effectively adding a binary control variable for each individual, or subtracting the within-individual mean of each variable (the "within" estimator). However, you may want to apply fixed effects to other models like logit or probit. This is usually possible (depending on the model), but if you just add a set of binary controls or subtract within-individual means, it won't work very well. Instead, look for a command specifically designed to implement fixed effects for that model.
- If you are using fixed effects to estimate the causal effect of a variable **X**, individuals with more variance in **X** will be weighted more heavily (Gibbons, Serrano, & Urbancic 2019, ungated copy [here](http://gibbons.bio/docs/bfe.pdf). You may want to consider weighting your regression by the inverse within-individual variance of **X**.

## Also Consider

- [[Random effects]]
- You may want to consider [[clustering your standard errors|Cluster-Robust Standard Errors]] at the same level as your fixed effects.

# Implementations

## R

We will demonstrate fixed effects in two ways: using `felm` from the `lfe` package, and `lm_robust` from the `estimatr` package. The syntax for the latter is easier, but the package is newer so there may be some remaining issues.

Both packages use the Method of Alternating Projections to "sweep out" the fixed effects and avoid estimating them directly.

```r
# If necessary, install lfe and/or estimatr
# install.packages('lfe')
# install.packages('estimatr')
library(lfe)

# Read in data from the College Scorecard
df <- read.csv('https://raw.githubusercontent.com/NickCH-K/LOST/master/Data/Fixed_Effects_in_Linear_Regression/Scorecard.csv')
# Calculate proportion of graduates working
df$prop_working <- df$count_working/(df$count_working + df$count_not_working)

# A felm formula is constructed as:
# outcome ~
# covariates |
# fixed effects |
# instrumental variables specification | 
# cluster variables for standard errors

# Here let's regress earnings_med on prop_working
# with institution name and year as our fixed effects
# And clusters for institution name
fe_model <- felm(earnings_med ~ prop_working | inst_name + year | 0 | inst_name, data = df)

# Look at our results
summary(fe_model)

# To do the same thing with estimatr and lm_robust
# We instead specify the fixed_effects and clusters options
library(estimatr)
fe_model_estimatr <- lm_robust(earnings_med ~ prop_working,
                               fixed_effects = ~inst_name + year,
                               clusters = inst_name,
                               data = df)
summary(fe_model_estimatr)
```
