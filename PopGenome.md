PopGenome on [CRAN](http://cran.r-project.org/web/packages/PopGenome/index.html)  
PopGenome [manual](http://cran.r-project.org/web/packages/PopGenome/PopGenome.pdf)  
PopGenome [vignettes](http://cran.r-project.org/web/packages/PopGenome/vignettes/An_introduction_to_the_PopGenome_package.pdf)  
PopGenome [paper](http://mbe.oxfordjournals.org/content/31/7/1929.full)


To run `ms` and `msms`, we need to put the executable/folder in our workspace. For `ms`, download the `ms` source code [here](http://home.uchicago.edu/rhudson1/source/mksamples.html), upload to Kure, and compile using `gcc -o ms ms.c streec.c rand1.c -lm`. Finally, take the `ms` executable and put it in the PopGenome folder. 

Looking for selective sweeps:

Hitchiking events can "greatly reduce differentiation among subdivided populations" ([Kim 2002](http://www.ncbi.nlm.nih.gov/pmc/articles/PMC1461968/pdf/11861577.pdf), [Stephan 1998](http://www.ncbi.nlm.nih.gov/pmc/articles/PMC20433/)). Could the fact that we see essentially zero structuring in the _P. vivax_ populations indicate that there's lots of selective sweeps going on in these populations? 

####Hypotheses to Explain Difference in Pv and Pf Population Structure:

1. _P. vivax_ is better at recombining with broadly dispersed isolates.
2. Hitchiking events keep differentiation between subpopulations low. Implication would be that there are more hitchiking events in _P. vivax_ than in _P. falciparum_. Does "background selection" have some light to shed on this?


Since we have the first sympatric whole-genome datasets, we could maybe test out some of these hypotheses to figure out what the truth is.