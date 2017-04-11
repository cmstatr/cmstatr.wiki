Welcome to the cmstat wiki!

# Some useful functions

```r
kB <- function(n) {
  zB <- qnorm(0.90)
  t95 <- qt(0.95, df = n - 1, ncp = zB * sqrt(n))
  return(t95 / sqrt(n))
}
```
