Interested in a couple approaches to this: 

[IBDseq](http://faculty.washington.edu/browning/ibdseq.html#introduction) is one option. However, I think it only identifies regions of shared identity in pairwise samples. Genotypes should be diploid unphased (X/X). A working commandline  is here:

    java -Xmx4000m -jar ibdseq.r1206.jar nthreads=2 gt=lumpy.pass.diploid.vcf out=res chrom=Pv_Sal1_chr06