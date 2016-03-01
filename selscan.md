[`selscan`](http://mbe.oxfordjournals.org/content/early/2014/07/25/molbev.msu211) is a new program that looks for positive selection. Source code and binaries [here](https://github.com/szpiech/selscan). To compile on Kure, must comment the OSX lines and uncomment the Linux lines in the `src/Makefile`. The `make selscan` and put that binary in `/proj/julianog/bin`.

Implements the following three methods:

* [EHH](http://www.ncbi.nlm.nih.gov/pubmed/12397357?dopt=Abstract) looks at haplotype-block decay in a population.  
* [XP-EHH](http://www.ncbi.nlm.nih.gov/pubmed/17943131?dopt=Abstract) will compare haploype-block decay between two populations.  
* [iHS](http://journals.plos.org/plosbiology/article?id=10.1371/journal.pbio.0040072) somehow builds on EHH.
* [nSL](http://mbe.oxfordjournals.org/content/31/5/1275.full.pdf+html) is similar to iHS but doesn't require a genetic map (in cM) and can detect soft sweeps. More robust to recombination rate variation than the others.

So one issue is going to be that the VCF GT field must be coded X/X, diploid style. Not sure if this is exactly fair, but going to turn 0 into 0/0 and 1 into 1/1.

    sed 's/\t0:/\t0\/0:/g' our_goods_UG.pass.vcf | sed 's/\t1:/\t1\/1:/g' > our_goods_UG.pass.diploid.vcf

Also, apparently I need to split by chromosome:

```
for i in 01 02 03 04 05 06 07 08 09 10 11 12 13 14
do

grep "^#\|^Pv_Sal1_chr$i" our_goods_UG.pass.diploid.vcf > chr$i.vcf

done
```

####2016-01-13
I wasn't able to find any signatures of selection in my _P. vivax_ Cambodia data. Not sure if that's because I don't know what I'm doing or because there's nothing there to find. So, I'm going to run nSL on the Gambia genomes to see if I can find what they found. Paper [here](http://mbe.oxfordjournals.org/content/31/6/1490.full.pdf+html). Details of how I got the genomes [here](https://github.com/christianparobek/cambodiaWGS/wiki/otherPops).

```
# make it diploid style
sed 's/\t0:/\t0\/0:/g' guinea.pass.vcf | sed 's/\t1:/\t1\/1:/g' > guinea.pass.diploid.vcf 

# split by chromosome
for i in 01 02 03 04 05 06 07 08 09 10 11 12 13 14
do
grep "^#\|^Pf3D7_$i\_v3" guinea.pass.diploid.vcf > chr$i.vcf
done

# calculate nSL
for i in 01 02 03 04 05 06 07 08 09 10 11 12 13 14
do
../bin/linux/selscan --nsl --vcf chr$i.vcf --out chr$i.res --skip-low-freq --maf 0.05
done

## DO I NEED TO NORMALIZE??
./norm --ihs --files chr$i.res.nsl.out > chr$i/.res/nsl/norm
```

A potential problem I just found is with the format of the VCF file. I'm having to convert it to diploid by adding pseudo haplotypes in there... is that a problem? I don't think so from looking at the nSL calculation... at least not for un-normalized, because the ancestral freq is always divided by derived frequency. 

Also, instead of filtering out minor alleles in GATK, I could filter out in selscan: 

    --skip-low-freq --maf 0.05 #(which is the default) 

Do it for _P. vivax_:

```
sed 's/\t0:/\t0\/0:/g' our_goods_UG.pass.vcf | sed 's/\t1:/\t1\/1:/g' > our_goods_UG.pass.diploid.vcf

for i in 01 02 03 04 05 06 07 08 09 10 11 12 13 14
do
     grep "^#\|^Pv_Sal1_chr$i" our_goods_UG.pass.diploid.vcf > chr$i.vcf
     ../bin/linux/selscan --nsl --vcf chr$i.vcf --out chr$i.res --skip-low-freq --maf 0.05
done
```

This gave kind of a gimish of results - no locus stood out as under strong positive selection in the _P. vivax_ genome. Even though nSL is supposed to be more sensitive and easier to use than iHS, we still want to use iHS to as well because it's more established and more commonly used. Problem is to make a genetic map. Apparently this can be done using LDhat...

####2016-01-26
Some clues: Auton et al. published genetic maps in both Science ([methods here](http://classic.sciencemag.org/content/suppl/2012/03/14/science.1216872.DC1/Auton.SOM.pdf)) and PLOS Genetics ([methods here](http://journals.plos.org/plosgenetics/article/asset?unique&id=info:doi/10.1371/journal.pgen.1003984.s020)). In both cases, he split the genome into 4000 SNP windows with a 200 SNP overlap and estimated recombination rates independently for each window using LDhat _interval_: block penalty 5, 60M MCMC iterations, sampling every 40K iterations, and the first 500 samplings (i.e. first 20M iterations) were discarded. Moreover, any intervals with an estimate of >= 100 was zeroed out, and the surrounding 50 SNPs in each direction were also zeroed out. Once you have rho values, you must multiply by [100/4Ne](http://sourceforge.net/p/ldhat/mailman/ldhat-help/thread/072A5A8101E2734E858CEE665023B2986C80287A@SRVUNIMBX01.uni.au.dk/) to convert to cM for `selscan`. Does this apply to haploids?

####2016-02-16
Just getting back to this now. Chang [used LDhat](https://mbe.oxfordjournals.org/content/early/2012/07/24/molbev.mss161.full#sec-2) in her MBE paper to make a genetic map for the iHS analysis. Seems like she didn't break up the genome into little blocks for subanalysis like Auton did. Looking into this more, it looks like Auton [recommends breaking up into blocks](https://www.biostars.org/p/93330/) if you have a huge genome segment (multiple Mb) and hope to estimate mean rho over the whole segment. Although `stat` produces an estimate of mean rho, I don't think we care about that, so perhaps we can forego breaking into blocks. Here's a nice and transparent explanation of some [legume recombination](https://gbe.oxfordjournals.org/content/4/5/726.full).

####2016-02-17
Here's the plan:

VCF --> VCFtools --> ldhat.sites & ldhat.locs --> LDhat --> map --> plinkize the map --> map --> selscan (iHS) --> normalize within allele-freq bins --> convert to p-values --> plot the p-values.

And now some notes about it. When VCFtools converts VCF -> locs file, it puts physical coords in KB! This is good. And the last three steps (normalizing, converting to p-values, and plotting that) is taken from [Chang 2012](http://mbe.oxfordjournals.org/content/29/11/3427.full.pdf+html).

####2016-02-03
Wrote an R script ``

iHS output headers:

    <locusID> <physicalPos> <'1' freq> <ihh1> <ihh0> <unstandardized iHS>


####2016-03-01
I have the nSL and iHS working now. For iHS, I needed to raise the ehh cutoff because at the default 0.05 it was hitting the ends of the chromosomes for all chrs except 12, 13, 14 which are presumably the longest. Now that we have some loci identified, we want to look at these more closely using EHH. The following EHH command works to give some results, but haven't had time to look at them yet or understand what they mean. This is for the big nSL value on chromosome 14 in the pv_mono group.

```
selscan --ehh locus1511 --vcf /proj/julianog/users/ChristianP/cambodiaWGS/selscan/pv_mono/chr14.vcf --map /proj/julianog/users/ChristianP/cambodiaWGS/geneticMap/pv_mono/14.map --out ehh_pvmono_chr14
```

One idea APM used was to draw those cool graphs using `rehh`.