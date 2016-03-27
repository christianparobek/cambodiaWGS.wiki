I am trying again to get a sense of the percent of genes that are covered to a certain depth. I kind of tackled this before, see [here](https://github.com/christianparobek/gatk_pipeline/wiki/DepthOfCoverage) and [here](https://github.com/christianparobek/gatk_pipeline/wiki/DoCIntervals), but this might be a more rigorous way of doing it. Apparently some people don't like GATK's `DepthOfCoverage` because it can be opaque in the filters it applies.

So, need to make a list of genes in the Pf and Pv genomes:

```
grep -v "^#" /proj/julianog/refs/Pf3D7_v13.0/PlasmoDB-13.0_Pfalciparum3D7.gff | grep "gene" | cut -d$'\t' -f1,4,5 | sort -u > pf3D7_v13_genes.bed
wc -l pf3D7_v13_genes.bed

grep -v "^#" /proj/julianog/refs/PvSAL1_v13.0/PlasmoDB-13.0_PvivaxSal1.gff | grep "gene" | cut -d$'\t' -f1,4,5 | sort -u > pvSal1_v13_genes.bed
wc -l pvSal1_v13_genes.bed
```

I wrote a script to calculate the actual percent of genes in each sample that has average per-gene coverage of at least X reads. It is here: https://github.com/christianparobek/utils/blob/master/geneDepth.sh.