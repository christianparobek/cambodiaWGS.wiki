I am trying again to get a sense of the percent of genes that are covered to a certain depth. I kind of tackled this before, see [here](https://github.com/christianparobek/gatk_pipeline/wiki/DepthOfCoverage) and [here](https://github.com/christianparobek/gatk_pipeline/wiki/DoCIntervals), but this might be a more rigorous way of doing it. Apparently some people don't like GATK's `DepthOfCoverage` because it can be opaque in the filters it applies.

So, need to make a list of genes in the Pf and Pv genomes:

```

```

bedtools coverage -a intervals/pf3D7_v13_genes.bed -b aln/BB052.realn.bam