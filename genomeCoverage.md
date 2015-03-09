First, determine the genome-wide depth of coverage for each sample using `bamtools genomecov`. The plot the data in `R`. All this is in my `snakemake` file.

Looking at the data, I'm going to exclude all samples with <5x coverage at <80% of the genome. Samples at or above this level seem to hold up pretty well at 10x coverage as well, but below this the 10x coverage really falls off fast. So we'll exclude:

* OM124
* OM114
* OM325
* OM303
* OM074
* OM108
* OM125
* OM105

That should leave us with 70 of our own samples (78-8) for haplotype calling. 