## Welcome to the cambodiaWGS wiki!

I will document my analysis through this wiki. The associated scripts (and results?) will be kept in this repo.

###Getting Additional Populations:
* getting [otherPops](https://github.com/christianparobek/cambodiaWGS/wiki/otherPops)
* getting [liftOver](https://github.com/christianparobek/cambodiaWGS/wiki/liftOver) coordinates to compare my population with Miotto's SNP calls

###Steps to good SNP-call data:
* [HaplotypeCaller](https://github.com/christianparobek/cambodiaWGS/wiki/HapCaller) - decided that I should look into GATK's `HaplotypeCaller`
* [genomeCoverage](https://github.com/christianparobek/cambodiaWGS/wiki/genomeCoverage) - using `bedtools` and/or GATK's `DepthOfCoverage`.
* [variantCalling](https://github.com/christianparobek/cambodiaWGS/wiki/variantCalling) - documented as part of the gatk_pipeline repo and the `HaplotypeCaller` updates are documented here.
* [weakestLinks](https://github.com/christianparobek/cambodiaWGS/wiki/weakestLink) - remove the lowest-coverage samples prior to downstream analysis. Gives us a shot at getting full haplotypes for all SNPs.
* [variantFiltering](https://github.com/christianparobek/cambodiaWGS/wiki/variantFiltering) - modeled loosely after [Manske et al](http://www.nature.com/nature/journal/v487/n7407/full/nature11174.html).

###Multiplicity of Infection:
* [Fws](https://github.com/christianparobek/cambodiaWGS/wiki/Fws) - using my `Rmd` Fws script to decide monoclonal vs multiclonal.
* [estMoi](https://github.com/christianparobek/cambodiaWGS/wiki/estMoi) - using this `perl` script to calculate an actual MOI for each of my Pv and Pf samples.
* [_pvmsp1_ deep sequencing](https://github.com/christianparobek/cambodiaWGS/wiki/pvmsp1DeepSeek) - Deen deep sequenced all these to get a sense of MOI. Want to see how well it agrees with Fws and estMoi.

###Population Differentiation:
* [PopGenome](https://github.com/christianparobek/cambodiaWGS/wiki/PopGenome) - the "Swiss Army Knife" package for population genetic analyses.
* [vcf2structure](https://github.com/christianparobek/cambodiaWGS/wiki/vcf2structure) - VCF file format must be converted to `STRUCTURE` format for both `STRUCTURE` and `adegenet` analysis.
* [`structure`](https://github.com/christianparobek/cambodiaWGS/wiki/STRUCTURE)
* [`adegenet`](https://github.com/christianparobek/cambodiaWGS/wiki/adegenet) - this is for PCA in `R`
* [recombination](https://github.com/christianparobek/cambodiaWGS/wiki/recombination)
* Derrick's [dupFinder](https://github.com/christianparobek/cambodiaWGS/wiki/dupFinder)
* [Structural Variant Analysis](https://github.com/christianparobek/cambodiaWGS/wiki/structVariants) - Using primarily LUMPY.
* [mal10mal13](https://github.com/christianparobek/cambodiaWGS/wiki/mal10mal13) - Jess suggested that we look to see if these mutations, described in Michele's Lancet ID paper, correlate with CP group.

###Selective Sweeps:
* [hapFLK](https://forge-dga.jouy.inra.fr/projects/hapflk) - Andrew found this and recommended. Looks like it is sensitive and specific for sweeps even in complicated demographic backgrounds, because it makes extended haplotypes, then does Fst on those, somehow.
* [`selscan`](https://github.com/christianparobek/cambodiaWGS/wiki/selscan) - This does iHS, EHH, XP-EHH, and something even newer. What I'm going to try to use for looking at selection.
* [`rehh`](https://github.com/christianparobek/cambodiaWGS/wiki/rehh) - This is what Andrew used to make bifurcation diagrams for EHH stats.
* [Identity by Descent](https://github.com/christianparobek/cambodiaWGS/wiki/ibd) - A related question to selective sweeps is identity by descent - finding genomic fragments that are shared among samples.

###Cool Images:
* [`circos`](https://github.com/christianparobek/cambodiaWGS/wiki/circos) - Cool, `perl`-based circular image maker. But I actually ended up using `circlize` in R.

###Bottlenecks:
* [Loss of Rare Alleles](https://books.google.com/books?id=Evh1UD3ZYWcC&pg=PA161&lpg=PA161&dq=bottleneck+loss+of+rare+alleles&source=bl&ots=pM2MmqV_SO&sig=Nbb1xYh4LzN6MwpJJLRa-61Csbc&hl=en&sa=X&ei=i6nkVN6yN8O-ggSSoIEI&ved=0CEMQ6AEwBQ#v=snippet&q=%22rare%20alleles%20can%20be%20lost%20quickly%20in%20small%20populations%22&f=false) - If we find a greater loss of rare alleles in _P. falciparum_ than in _P. vivax_, then maybe that's evidence that _P. falciparum_ has undergone a greater genetic bottleneck than _P. vivax_.

###Demography
* [dadi](https://github.com/christianparobek/cambodiaWGS/wiki/dadi) - Inference of population demographic parameters. What Hartl used in their MBE paper.

###Miscellaneous
* [snpEff](https://github.com/christianparobek/cambodiaWGS/wiki/snpEff) - Use it to predict SNP functions. Will be useful for subsetting variants for class analysis.
* [characterizeCoverage](https://github.com/christianparobek/cambodiaWGS/wiki/charCov) - Use `bedtools` to determine percent of genes covered to a certain depth.
* [resistanceSNPs](https://github.com/christianparobek/cambodiaWGS/wiki/resSNP) - Want to determine the frequency of variants in resistance genes for Pv and Pf.
* [exonuclease](https://github.com/christianparobek/cambodiaWGS/wiki/exonuc) - Exploring association between CP groups and Chr 13 Exo 415 mutation. 