To speed up the `structure` analysis, I want to parallelize it on Kure. Mike and Sandeep installed it as a module on 09-Dec-2014.

Musings about `structure`:

1. Here is the [manual](http://pritchardlab.stanford.edu/structure_software/release_versions/v2.3.4/structure_doc.pdf).
2. The Bayesian approach used in `structure v1.0` assumed there was no LD between markers. In our data, many of our markers may be weakly (or even strongly!) linked. Fortunately, `structure v2.0` is able to account for linked loci (though maybe not strongly linked loci?). 
3. Documentation recommends starting out by using the ADMIXTURE model. It is enabled by default, in _extraparams_.
4. According to the documentation, definitely use LOCPRIOR (low false positive rate of detecting structure), but use without LOCPRIOR first. Will want to use the LOCISPOP to make my life easier.
5. If the genetic population structure predicted without LOCPRIOR matches the structure of the collection sites, then I can enable USEPOPINFO to detect migrants or hybrids. If the genetics don't match the location data, then maybe I shouldn't use USEPOPINFO. If I use USEPOPINFO, I'll have to set a value for MIGPRIOR as well.
6. Should I try the LINKAGE model? This model is does not deal with tightly linked data, but they say it performs better than the original ADMIX model for studying admixed populations. Downside is that we need to provide a genetic map for using this model. Also, it's not compatible with the LOCPRIOR.
7. How many burn-in steps and MCMC replicates to run? Need to run burn-ins until parameters converge? Here is a somewhat useful [tutorial](http://pritchardlab.stanford.edu/software/timelapse.html). Looks like alpha starts at 1.0 and we want it to drop way below that (0.02ish?) before we can say the program has converged.
8. Maybe want to play around with correlated and uncorrelated allele frequencies?

####Intial Results (12 Dec 2014) - _P. vivax_
I first did a small handful of runs:

* ADMIX=TRUE
* LOCPRIOR=FALSE
* reps=5
* k=1-10
* 10k sampled SNPs

The results were messy and incomprehensible. So we decided to try the following:

* ADMIX=TRUE
* LOCPRIOR=FALSE (n=20) and TRUE (n=20)
* reps=20
* k=1-10
* 10k sampled SNPs

Results were still difficult to interpret, but it seems like we don't have any structure.

####_P. falciparum_ results (17 Feb 2015; data not done yet, only 9289 SNPs and 41 samples)

* ADMIX=TRUE
* LOCPRIOR=FALSE (n=20) and TRUE (n=20)
* reps=20
* k=1-10
* 9289 SNPs

With LOCPRIOR=FALSE, `StructureHarvester` predicts 5 populations (by delta K). Not sure what turning on LOCPRIOR=TRUE will do. It looks like it makes things messy. With LOCPRIOR=FALSE, K was clearly 5, but with LOCPRIOR=TRUE it muddies the waters quite a bit. So, since we clearly have structure within populations (OM), I vote that we use LOCPRIOR=FALSE.