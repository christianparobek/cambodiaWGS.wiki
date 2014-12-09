To speed up the `STRUCTURE` analysis, I hope to use the [_ParallelStructure_](http://www.plosone.org/article/info%3Adoi%2F10.1371%2Fjournal.pone.0070651) package for `R`. It allows subsetting and distribution across multiple processors. More specific documentation [here](http://parallstructure.r-forge.r-project.org/ParallelStructure.pdf).

The _Rmpi_ package is a dependency, and it's already installed on Kure. I installed _ParallelStructure_ on Kure using:

> install.packages("ParallelStructure", repos="http://R-Forge.R-project.org")    
> (.packages()) ## use this to see which packages are installed

This installed _ParallelStructure_ to the /R folder in my home directory.