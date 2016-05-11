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
3. Gates & WHO anti-ART-R interventions have reduced _P. falciparum_'s ability to recombine and has fractured this population into subpopulations while it has not had the same effect on _P. vivax_ in Cambodia.
4. There are different genetic backgrounds in Cambodian _P. falciparum_ that are being maintained for whatever reason (ART-R?), whereas that's not the case for _P. vivax_.


Since we have the first sympatric whole-genome datasets, we could maybe test out some of these hypotheses to figure out what the truth is.

For all of our gene- and exon-wise tests, is the fact that we have MOI>1 in many samples a big problem? If it calculates stats (Tajima's D, Fst) by allele, then could these MOI>1 samples be introducing false alleles into the population? SNP-by-SNP, MOI>1 is not a problem. But maybe it is gene-by-gene?

#####05 May 2015
Got a list of _P. vivax_ and _P. falciparum_ orthologs from PlasmoDB. Susanne helped me I think. These should be all the orthologs for which there is a 1:1 comparison - one from Pv and one from Pf. To process the file I downloaded from PlasmoDB, I did this:

    grep "PVX" GenesByOrthologs_summary.txt | grep -v ", PF" | cut -f 1,2 > pv_pf_orthologs.txt

#####23 May 2015
GO term enrichment is possible with PlasmoDB. When I take the list of genes with a detaTajD < -3 (i.e. genes which have a higher Tajima's D in _P. falciparum_ than in _P. vivax_), we find a Bonferroni-corrected p-value of ~0.025 for metal/cation/ion-binding proteins. This is a 5x enrichment (23 genes out of a background of 434). On the other extreme, for the genes with deltaTajD > 1 (i.e. genes that have higher Tajima's D in _P. vivax_ than in _P. falciparum_), there may be a slight but statistically significant enrichment for genes that are part of celluar differentiation / developmental processes.

#####11 April 2016
Nick B is working on coalescent simulations to get selection-less distribution of Tajima's D values to compare our observed Tajima's D values against. He ran into trouble because he had a different number of genes in his simulated data than I did in my PopGenome GFF files. Most of this difference was due to what we were excluding. So, Nick is excluding Paralogs (Neafsey or var/stevor/rifin), subtelomeres, AAKMs (for Pv), and Mito/Apico. This leaves him with 4909 Pv and 5293 Pf genes. So I need to subset my Pf and Pv GFF files similarly, and then split them, hopefully giving me the same number of genes in the end. These notes and work are at `gff_prepper.sh`.