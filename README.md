# OptOTrials

Optimal two-stage designs for randomized clinical trials with ordered
categorical outcomes.

`OptOTrials` constructs and evaluates one- and two-stage, two-arm designs
based on the proportional-odds score test, the Mann-Whitney-Wilcoxon test,
and the win odds test, with futility-only or futility-and-superiority interim
monitoring and five optimality criteria.

## Installation

```r
# Released version from CRAN
install.packages("OptOTrials")

# Development version from GitHub
# install.packages("remotes")
remotes::install_github("yeonheepark/OptOTrials")
```

## Example

```r
library(OptOTrials)

p1 <- c(0.2, 0.5, 0.2, 0.1)   # control category probabilities
p2 <- c(0.4, 0.3, 0.2, 0.1)   # experimental category probabilities

# Futility-only two-stage design, Mann-Whitney-Wilcoxon test, criterion 1
d <- rule(alpha = 0.05, beta = 0.20, p1, p2,
          test = "M", stopping = "F", criterion = 1)
d

# Operating characteristics by simulation
op(d, nsim = 10000, seed = 1234)
```

See `vignette("OptOTrials")` for a full workflow.

## Reporting problems

Please report bugs and feature requests at
<https://github.com/yeonheepark/OptOTrials/issues>.

## Reference

Park, Y. (2025). Optimal two-stage group sequential designs with ordered
categorical outcomes. *PLOS ONE*. <https://doi.org/10.1371/journal.pone.0318211>

## License

GPL-3
