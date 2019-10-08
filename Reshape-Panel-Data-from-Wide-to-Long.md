# Reshape Panel Data from Wide to Long

Panel data is data in which individuals are observed at multiple points in time. There are two standard ways of storing this data:

In wide format, there is one row per individual. Then, for each variable in the data set that varies over time, there is one column per time period. For example:

| Individual | FixedCharacteristic | TimeVarying1990 | TimeVarying1991 | TimeVarying1992 |
|------------|---------------------|-----------------|-----------------|-----------------|
| 1          | C                   | 16              | 20              | 22              |
| 2          | H                   | 23.4            | 10              | 14              |

This format makes it easy to perform calculations across multiple years.

In long format, there is one row per individual per time period:

| Individual | FixedCharacteristic | Year | TimeVarying |
|------------|---------------------|------|-------------|
| 1 | C | 1990 | 16 |
| 1 | C | 1991 | 20 |
| 1 | C | 1992 | 22 |
| 2 | H | 1990 | 23.4 |
| 2 | H | 1991 | 10 |
| 2 | H | 1992 | 14 |

This format makes it easy to run models like [[fixed effects|fixed effects]]. 

Reshaping is the method of converting wide-format data to long and [[vice versa|reshape panel data from long to wide]].

## Keep in Mind

- If your data has multiple observations per individual/time, then standard reshaping techniques generally won't work.
- It's a good idea to check your data by directly looking at it both before and after a reshape to check that it worked properly.

## Also Consider

- To go in the other direction, [[reshape from long to wide|reshape panel data from long to wide]].
- [[Determine the observation level of a data set|determine the observation level of a data set]].

# Implementations

## NAME OF LANGUAGE/SOFTWARE 1

```identifier for language type, see this page: https://github.com/jmm/gfm-lang-ids/wiki/GitHub-Flavored-Markdown-%28GFM%29-language-IDs
Commented code demonstrating the technique
```

## Stata

```
* Load blood pressure data in wide format, which contains
* bp_before and bp_after
sysuse bpwide.dta

* (1)
* Think about the set of variables that identify individuals
* Here it's patient
* this will go in i(), so we have i(patient)

* (2)
* Think about the set of variables that vary across time
* here's it's bp_
* Note the inclusion of the _, so that "before" and "after"
* will be our time periods
* this will be one of our "stub"s

* (3)
* Think about what we want the new time variable to be called
* I'll just call it "time", and this goes in j(), so we have j(time)

* Syntax is:
* reshape long stub, i(individualvars) j(newtimevar)
* So we have
reshape long bp_ i(patient) j(time) s
* Where the s indicates that our time variable is a string ("before", "after")
* Note that simply typing 
reshape
* will show the syntax for the function

```