To speed up the `structure` analysis, I want to parallelize it on Kure. 

Musings about `structure`:

1. The Bayesian approach used in `structure v1.0` assumed there was no LD between markers. In our data, many of our markers may be weakly (or even strongly!) linked. Fortunately, `structure v2.0` is able to account for linked loci. Need to figure out how to turn this on...
2. How many burn-in steps and MCMC replicates to run? Need to run burn-ins until parameters converge?



hope to use the [_ParallelStructure_](http://www.plosone.org/article/info%3Adoi%2F10.1371%2Fjournal.pone.0070651) package for `R`. It allows subsetting and distribution across multiple processors. More specific documentation [here](http://parallstructure.r-forge.r-project.org/ParallelStructure.pdf).

The _Rmpi_ package is a dependency, and it's already installed on Kure. I installed _ParallelStructure_ on Kure using:

> install.packages("ParallelStructure", repos="http://R-Forge.R-project.org")    
> (.packages()) ## use this to see which packages are installed

This installed _ParallelStructure_ to the ~/R directory on Kure.