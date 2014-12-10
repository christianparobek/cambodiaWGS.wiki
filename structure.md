To speed up the `structure` analysis, I want to parallelize it on Kure. 

Musings about `structure`:

1. The Bayesian approach used in `structure v1.0` assumed there was no LD between markers. In our data, many of our markers may be weakly (or even strongly!) linked. Fortunately, `structure v2.0` is able to account for linked loci. Need to figure out how to turn this on. Here is the [manual](http://pritchardlab.stanford.edu/structure_software/release_versions/v2.3.4/structure_doc.pdf). Should try with ADMIXTURE model first, as the documentation says this is a good place to start for most analyses. Should try using a LINKAGE model? This model is does not deal with tightly linked data... but they say it performs better than the original ADMIX model for studying admixed populations... but it says we need to provide a genetic map for using this model. Should try with and without LOCPRIOR + LOCISPOP. Want to try out GENSBACK and MIGPRIOR too??? According to the documentation, definitely use LOCPRIOR (low false positive rate of detecting structure), but use without LOCPRIOR first. LOCPRIOR is incompatible with the linkage model. USEPOPINFO can detect migrants or hybrids if there are strong differences between our populations. Before running USEPOPINFO, need to run without population information (i.e. run without LOCPRIOR) to make sure that the genetic structure is in rough agreement with the location-based structure. If I do use this model, I will have to set a value for MIGPRIOR as well.
2. How many burn-in steps and MCMC replicates to run? Need to run burn-ins until parameters converge?
3. Do I need to do anything about estimating a recombination rate?
4. Maybe want to play around with correlated and uncorrelated allele frequencies?



hope to use the [_ParallelStructure_](http://www.plosone.org/article/info%3Adoi%2F10.1371%2Fjournal.pone.0070651) package for `R`. It allows subsetting and distribution across multiple processors. More specific documentation [here](http://parallstructure.r-forge.r-project.org/ParallelStructure.pdf).

The _Rmpi_ package is a dependency, and it's already installed on Kure. I installed _ParallelStructure_ on Kure using:

> install.packages("ParallelStructure", repos="http://R-Forge.R-project.org")    
> (.packages()) ## use this to see which packages are installed

This installed _ParallelStructure_ to the ~/R directory on Kure.