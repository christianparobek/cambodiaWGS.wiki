## Welcome to the cambodiaWGS wiki!

I will document my analysis through this wiki. The associated scripts (and results?) will be kept in this repo.

###Getting Additional Populations:
* getting [otherPops](https://github.com/christianparobek/cambodiaWGS/wiki/otherPops)

###Steps to good SNP-call data:
* [variantCalling](https://github.com/christianparobek/cambodiaWGS/wiki/variantCalling) - documented as part of the gatk_pipeline repo and the `HaplotypeCaller` updates are documented here.
* [weakestLinks](https://github.com/christianparobek/cambodiaWGS/wiki/weakestLink) - remove the lowest-coverage samples prior to downstream analysis. Gives us a shot at getting full haplotypes for all SNPs.
* [variantFiltering](https://github.com/christianparobek/cambodiaWGS/wiki/variantFiltering) - modeled loosely after [Manske et al](http://www.nature.com/nature/journal/v487/n7407/full/nature11174.html).

###Population Differentiation:
* [PopGenome](https://github.com/christianparobek/cambodiaWGS/wiki/PopGenome) - the "Swiss Army Knife" package for population genetic analyses.
* [vcf2structure](https://github.com/christianparobek/cambodiaWGS/wiki/vcf2structure) - VCF file format must be converted to `STRUCTURE` format for both `STRUCTURE` and `adegenet` analysis.
* [`structure`](https://github.com/christianparobek/cambodiaWGS/wiki/STRUCTURE)
* [`adegenet`](https://github.com/christianparobek/cambodiaWGS/wiki/adegenet) - this is for PCA in `R`
* [recombination](https://github.com/christianparobek/cambodiaWGS/wiki/recombination)
* Derrick's [dupFinder](https://github.com/christianparobek/cambodiaWGS/wiki/dupFinder)
* [Structural Variant Analysis](https://github.com/christianparobek/cambodiaWGS/wiki/structVariants)

###Selective Sweeps:
* [hapFLK](https://forge-dga.jouy.inra.fr/projects/hapflk) - Andrew found this and recommended. Looks like it is sensitive and specific for sweeps even in complicated demographic backgrounds, because it makes extended haplotypes, then does Fst on those, somehow.

###Cool Images:
* [`circos`](https://github.com/christianparobek/cambodiaWGS/wiki/circos) - Cool, `perl`-based circular image maker.