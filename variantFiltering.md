###variantFiltering

[Manske et al.](http://www.ncbi.nlm.nih.gov/pubmed/22722859) use a number of [filering criteria](http://www.nature.com/nature/journal/v487/n7407/extref/nature11174-s1.pdf) for filtering their 1M+ _P. falciparum_ variants down to ~80K. We have 200K+ _P. vivax_ variants, and would like to use only the highest quality variants among these.

After generating the combined VCF (n=78) and filtering for Neafsey's paralogs and TRF regions, we are left with 254,505 variants. We want to filter these heavily. Have decided to plot the distributions of:

- Quality By Depth (QD) - This is the variant confidence (from the `QUAL` field) divided by the unfiltered depth of non-reference samples. –GATK Documentation
- Fisher Score (FS) - Phred-scaled p-value using Fisher’s Exact Test to detect strand bias (the variation being seen on only the forward or only the reverse strand) in the reads. More bias is indicative of false positive calls. –GATK Documentation
- RMS Mapping Quality (MQ) - Root mean square mapping quality “provides an estimation of the overall mapping quality of reads supporting a variant call, averaged over all samples in a cohort. The root mean square is equivalent to the mean of the mapping qualities plus the standard deviation of the mapping qualities.” –GATK Documentation
- MQRankSum - This is the u-based z-approximation from the Mann-Whitney Rank Sum Test for mapping qualities (reads with ref bases vs. those with the alternate allele). Note that the mapping quality rank sum test can not be calculated for sites without a mixture of reads showing both the reference and alternate alleles, i.e. this will only be applied to heterozygous calls. –GATK DOcumentation
- ReadPosRankSum - This is the u-based z-approximation from the Mann-Whitney Rank Sum Test for the distance from the end of the read for reads with the alternate allele. If the alternate allele is only seen near the ends of reads, this is indicative of error. Note that the read position rank sum test can not be calculated for sites without a mixture of reads showing both the reference and alternate alleles, i.e. this will only be applied to heterozygous calls. –GATK Documentation

Plots of the distributions can be viewed here: (link to a github.io page??)

As we can see, for most of these quality criteria, there is a clear value below or above which we should make a quality cut. I will filter out all SNP entries with values:

- QD < 5
- FS > 10
- MQ < 60
- MQRankSum < -5
- ReadPosRankSum < -5

This leaves us with ~104K SNPs. In addition to this, we need to filter on three more criteria:

1. Withon-exon SNP coverage depth vs outside-exon SNP coverage depth. Fortunately, for _P. vivax_ it's about the same either way. See [depthFinder](https://github.com/christianparobek/cambodiaWGS/wiki/depthFinder).
2. Rare Allele Filtering - A SNP should occur in 1% of all reads OR occurs in at least 10 reads in one sample. It turns out all SNPs have MAF > 1%. So I guess everything passes this filter?
3. Coverage Filtering - We need to filter out SNPs that don't have >=5x coverage in >=80% of our samples. This step got rid of ~2K SNPs.

I guess this means we're done filtering? We have 102K high-quality SNPs.