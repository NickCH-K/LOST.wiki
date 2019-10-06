# Marginal Effects Plots

In many contexts, the effect of one variable on another might be allowed to vary. For example, maybe the effect of some intervention might be stronger for men than for women. Or maybe the relationship between income and mortality is nonlinear, so the effect of an additional dollar of income on mortality is different for someone earning $20,000/year than for someone earning $100,000/year.

A marginal effects plot displays the effect of **X** on **Y** for different values of **Z** (or **X**). The plot will often include confidence intervals as well.

## Keep in Mind

- Interactions often have poor statistical power, and you will need a lot of observations to tell if the effect of **X** on **Y** is different for Group 1 than it is for Group 2.
- Make sure your graph has clearly labeled axes, so readers can tell whether your y-axis is the predicted value of **Y** or the marginal effect of **X** on **Y**.
- A marginal effects plot will look pretty different depending on whether the variable the effect is interacted with is a continuous variable (in which case the graph will often be a smooth line plot) or a discrete or factor variable (in which case bar plots are more common). 

## Also Consider

- Consider performing a [[power analysis of interaction terms|power analysis for interactions]] before running your analysis to see whether you have the statistical power for your interactions
- [[Average marginal effects|average marginal effects]] or [[marginal effects at the mean|marginal effects at the mean]] can be used to get a single marginal effect averaged over your sample, rather than showing how it varies across the sample.

# Implementations

## R

```r
Commented code demonstrating the technique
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