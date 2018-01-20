Welcome to the cmstat wiki!

# Error Message Style Guide
[http://style.tidyverse.org/error-messages.html]

# Some useful functions

For a normal distribution, the k-factor for B-Basis is as follows. For A-Basis, replace the 0.90 with 0.99.

```r
kB <- function(n) {
  zB <- qnorm(0.90)
  t95 <- qt(0.95, df = n - 1, ncp = zB * sqrt(n))
  return(t95 / sqrt(n))
}
```

# kB
Hey Stefan,

I think I found it:

n <- 10
kb <- 1.282+exp(0.958 -0.52*log(n)+3.19/n)
[1] 2.364914

xbar <- 1250.13
sd <- 107.19
bbasis = xbar - kb*sd
[1] 996.6348


That’s the k factor formula that NCAMP reports use when “sample size is 16 or larger”. When sample size is 15 or below, the look up table should be used. I think this is a bug in the CMH-17 STAT spreadsheet.

Best Regards,
Billy

