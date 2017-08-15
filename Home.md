Welcome to the cmstat wiki!

# Some useful functions

For a normal distribution, the k-factor for B-Basis is as follows. For A-Basis, replace the 0.90 with 0.99.

```r
kB <- function(n) {
  zB <- qnorm(0.90)
  t95 <- qt(0.95, df = n - 1, ncp = zB * sqrt(n))
  return(t95 / sqrt(n))
}
```
