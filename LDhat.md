Also, see [myLD](https://github.com/christianparobek/cambodiaWGS/wiki/myLD) for a description of how I ended up bootstrapping for the linkage decay plot.

LDhat ([manual](https://github.com/auton1/LDhat/blob/master/manual.pdf)) is what many have recommended to use to estimate rho (population-scaled recombination rate). `r` is the per-generation recombination rate. Good review [here](http://www.ncbi.nlm.nih.gov/pubmed/14631356). However, it seems that LDhat won't draw those decay graphs - is this true?

I would like to use recombination to do two things:

1. Make a _P. vivax_ recombination paper
2. Do a formal test of whether the _P. falciparum_ subpopulations are clonal outbreaks. Planning to do this by measuring recombination / decay in the subpopulations and comparing that to similar sized random draws from the entire population.

To do #2 above, I could probably still use LDhat + bootstrapping, but I maybe won't get a figure out of it? Just a range of rhos? 