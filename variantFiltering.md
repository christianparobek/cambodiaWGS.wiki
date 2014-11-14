###variantFiltering

[Manske et al.](http://www.ncbi.nlm.nih.gov/pubmed/22722859) use a number of [filering criteria](http://www.nature.com/nature/journal/v487/n7407/extref/nature11174-s1.pdf) for filtering their 1M+ _P. falciparum_ variants down to ~80K. We have 200K+ _P. vivax_ variants, and would like to use only the highest quality variants among these.

####Manske's Criteria:
1. Consensus Quality (CQ), SNP Quality (SQ), and Minimum Map Quality (MMQ). CQ and SQ seem to be outputs specific to `samtools`, which they used for variant calling. Since we're using `BWA-MEM` + `GATK`, our variant calls are probably cleaner. Nonetheless, we should filter for quality too. In general, they plotted the distribution of these quality scores and drew a cutoff at the inflection point (if any existed). After filtering, they rechecked their results to ensure that filtering did not introduce any nucleotide bias, uniqueness score skewing, etc.
2. Rare Allele Filtering - check - occurs in 1% of all reads OR occurs in at least 10 reads in one sample.
3. Coverage Filtering - check. We also want to filter out SNPs that don't have >5? fold coverage in x% of our samples.
4. Uniqueness Filtering - the Andrew thing, kmer sizes across SNPs
5. Missingness Filtering - check
6. Hyperheterozygosity Filtering

want to do QD < X, FS > X, MQ < X, MQRankSum < X, ReadPosRankSum < X, 

