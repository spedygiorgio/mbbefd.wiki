#Coding convention

## Naming convention for R files
* for the MBBEFD distribution, distinguish parametrizations
    * first parametrization MBBEFD(a,b) : mbbefdR-1stparam.R, mbbefdCpp-1stparam.R
    * second parametrization MBBEFD(g,b) : mbbefdR-2ndparam.R, mbbefdCpp-2ndparam.R
* for one-inflated distributions
    * 1infl-xxx.R

## Naming convention for R functions (d, p, q, r)
* for the MBBEFD distribution, append the letter (d, p, q, r) + distr name in upper or lower case + R or C
    * first parametrization  : `dmbbefdR()`, `dmbbefdC()`
    * second parametrization : `dMBBEFDR()`, `dMBBEFDC()`
* for one-inflated distributions,  append the letter (d, p, q, r) + oi + distr name in lower case
    * `doi<origdistr>()` for example `doiunif()`

## mimic R functions
* arguments
    * `log` for `dfunc`
    * `log.p` for `pfunc` and `qfunc`
    * `lower.tail` for `pfunc` and `qfunc`
* NaN values
    * inconsistent probability `p<0` or `p>1`
    * invalid parameter
* recycling arguments

