# Marginal Effects Plots for Continuous Variables

In many contexts, the effect of one variable on another might be allowed to vary. For example, the relationship between income and mortality is nonlinear, so the effect of an additional dollar of income on mortality is different for someone earning $20,000/year than for someone earning $100,000/year. Or maybe the relationship between income and mortality differs depending on how many years of education you have.

A marginal effects plot displays the effect of **X** on **Y** for different values of **Z** (or **X**). The plot will often include confidence intervals as well.

To see how the effect of **X** varies for different values of **Z** when **Z** is a discrete or factor variable, see [[Marginal Effects Plots for Discrete Variables|marginal effects plots for discrete variables]].

## Keep in Mind

- Interactions often have poor statistical power, and you will generally need a lot of observations to tell if the effect of **X** on **Y** is different for two given different values of **Z**.
- Make sure your graph has clearly labeled axes, so readers can tell whether your y-axis is the predicted value of **Y** or the marginal effect of **X** on **Y**.

## Also Consider

- Consider performing a [[power analysis of interaction terms|power analysis for interactions]] before running your analysis to see whether you have the statistical power for your interactions
- [[Average marginal effects|average marginal effects]] or [[marginal effects at the mean|marginal effects at the mean]] can be used to get a single marginal effect averaged over your sample, rather than showing how it varies across the sample.

# Implementations

## R

The `interplot` package can plot the marginal effect of a variable **X** (y-axis) against different values of some variable. If instead you want the predicted values of **Y** on the y-axis, look at the `ggeffects` package.

```r
# Install relevant packages, if necessary:
# install.packages(c('ggplot2', 'interplot'))

# Load in ggplot2 and interplot
library(ggplot2)
library(interplot)

# Load in the txhousing data
data(txhousing)

# Estimate a regression with a nonlinear term
# and an interaction term
cubic_model <- lm(sales ~ listings + I(listings^2) + 
                    I(listings^3) + listings*date, 
                  data = txhousing)

# Get the marginal effect of var1 (listings)
# at different values of var2 (listings), with confidence ribbon.
# This will return a ggplot object, so you can 
# customize using ggplot elements like labs().
interplot(cubic_model, 
          var1 = "listings",
          var2 = "listings")+
  labs(x = "Number of Listings",
       y = "Marginal Effect of Listings")
# Try setting var2 = "date" to get the effect of listings at different values of date
```

## NAME OF LANGUAGE/SOFTWARE 2 WHICH HAS MULTIPLE APPROACHES

There are two ways to perform this technique in language/software 2.

First, explanation of what is different about the first way:

```identifier for language type, see this page: https://github.com/jmm/gfm-lang-ids/wiki/GitHub-Flavored-Markdown-%28GFM%29-language-IDs
Commented code demonstrating the technique
```

Second, explanation of what is different about the second way:

```identifier for language type, see this page: https://github.com/jmm/gfm-lang-ids/wiki/GitHub-Flavored-Markdown-%28GFM%29-language-IDs
Commented code demonstrating the technique
```