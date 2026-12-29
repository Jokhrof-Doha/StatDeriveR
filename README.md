# StatDeriveR

[![CRAN version](https://img.shields.io/cran/v/StatDeriveR)](https://cran.r-project.org/package=StatDeriveR)
[![CRAN downloads](https://cranlogs.r-pkg.org/badges/grand-total/StatDeriveR)](https://cran.r-project.org/package=StatDeriveR)
[![License: MIT](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE.md)

StatDeriveR shows how a result in mathematical statistics is derived, step by step, and then checks it by Monte Carlo simulation. It is written for students learning the theory, for instructors teaching it, and for anyone who wants a quick check on a derivation.

## Installation

```r
install.packages("StatDeriveR")
```

## Example

If X is uniform on (0, 1), what is the distribution of Y = X²?

```r
library(StatDeriveR)

obj <- derive_transform(
  dist = "uniform",
  params = list(min = 0, max = 1),
  transform = "x^2"
)
print(obj)                                 # the derivation, step by step

checked <- simulate_check(obj, n_sim = 5000)
plot(checked)                              # theory against simulation
```

Order statistics work the same way. This derives the minimum of five exponential observations:

```r
derive_orderstat(dist = "exponential", params = list(rate = 2), n = 5, r = 1)
```

## What it covers

| Function | Purpose |
| :-- | :-- |
| `derive_transform()` | Distribution of Y = g(X) |
| `derive_orderstat()` | Density of the r-th order statistic in a sample of size n |
| `simulate_check()` | Monte Carlo check of either result |

- **Distributions:** `uniform`, `exponential`, `normal`, `gamma`, `beta`
- **Transformations:** `x^2`, `sqrt(x)`, `1/x`, `log(x)`, `exp(x)`

## Reference

Hogg, R. V., McKean, J. W. and Craig, A. T. (2019). *Introduction to Mathematical Statistics* (8th ed.). Pearson.

Run `citation("StatDeriveR")` to cite the package. Please report problems in the [issue tracker](https://github.com/Jokhrof-Doha/StatDeriveR/issues).
