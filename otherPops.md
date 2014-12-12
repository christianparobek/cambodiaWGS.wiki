Want to compare our genomes to ALL previously published _P. vivax_ genomes. As far as I know, there are only two good sources of these genomes:

* [Neafsey 2012, Nature Genetics](http://www.ncbi.nlm.nih.gov/pubmed/22863733)
 * [Mauritania I](http://www.ebi.ac.uk/ena/data/view/SRR332413) - SRR332413
 * [North Korea](http://www.ebi.ac.uk/ena/data/view/SRR332562) - SRR332562
 * [Brazil I](http://www.ebi.ac.uk/ena/data/view/SRR332569) - SRR332569
 * [India VII](http://www.ebi.ac.uk/ena/data/view/SRR332913) - SRR332913
* [Chan 2012, PLoS NTDs](http://www.ncbi.nlm.nih.gov/pubmed/22970335)
 * [Cambodia 8](http://www.ebi.ac.uk/ena/data/view/SRR572648) - SRR572648
 * [Cambodia 15](http://www.ebi.ac.uk/ena/data/view/SRR572650) - SRR572650
 * [Cambodia 127](http://www.ebi.ac.uk/ena/data/view/SRR572649) - SRR572649
 * [Madagascar 8](http://www.ebi.ac.uk/ena/data/view/SRR570031) - SRR570031
 * [Madagascar 15](http://www.ebi.ac.uk/ena/data/view/SRR828416) - SRR828416
 * [Madagascar 19](http://www.ebi.ac.uk/ena/data/view/SRR572651) - SRR572651
 * [Belem](http://www.ebi.ac.uk/ena/data/view/SRR575087) - SRR575087 (monkey adapted)
 * [Sal-I Reseq](http://www.ebi.ac.uk/ena/data/view/SRR575089) - SRR575089
 * [Chesson](http://www.ebi.ac.uk/ena/data/view/SRR828528) - SRR828528
* Then there are the three refs we sequenced:
 * AMRU
 * Chesson
 * Indo

To `ftp` the Broad files:

>     wget ftp://ftp.sra.ebi.ac.uk/vol1/fastq/SRR332/SRR332413/SRR332413_1.fastq.gz
    wget ftp://ftp.sra.ebi.ac.uk/vol1/fastq/SRR332/SRR332413/SRR332413_2.fastq.gz
    wget ftp://ftp.sra.ebi.ac.uk/vol1/fastq/SRR332/SRR332562/SRR332562_1.fastq.gz
    wget ftp://ftp.sra.ebi.ac.uk/vol1/fastq/SRR332/SRR332562/SRR332562_2.fastq.gz
    wget ftp://ftp.sra.ebi.ac.uk/vol1/fastq/SRR332/SRR332569/SRR332569_1.fastq.gz
    wget ftp://ftp.sra.ebi.ac.uk/vol1/fastq/SRR332/SRR332569/SRR332569_2.fastq.gz
    wget ftp://ftp.sra.ebi.ac.uk/vol1/fastq/SRR332/SRR332913/SRR332913_1.fastq.gz
    wget ftp://ftp.sra.ebi.ac.uk/vol1/fastq/SRR332/SRR332913/SRR332913_2.fastq.gz

And to `ftp` the Cleveland Clinic files:

>     wget ftp://ftp.sra.ebi.ac.uk/vol1/fastq/SRR570/SRR570031/SRR570031_1.fastq.gz
    wget ftp://ftp.sra.ebi.ac.uk/vol1/fastq/SRR570/SRR570031/SRR570031_2.fastq.gz
    wget ftp://ftp.sra.ebi.ac.uk/vol1/fastq/SRR572/SRR572648/SRR572648_1.fastq.gz
    wget ftp://ftp.sra.ebi.ac.uk/vol1/fastq/SRR572/SRR572648/SRR572648_2.fastq.gz
    wget ftp://ftp.sra.ebi.ac.uk/vol1/fastq/SRR572/SRR572649/SRR572649_1.fastq.gz
    wget ftp://ftp.sra.ebi.ac.uk/vol1/fastq/SRR572/SRR572649/SRR572649_2.fastq.gz
    wget ftp://ftp.sra.ebi.ac.uk/vol1/fastq/SRR572/SRR572650/SRR572650_1.fastq.gz
    wget ftp://ftp.sra.ebi.ac.uk/vol1/fastq/SRR572/SRR572650/SRR572650_2.fastq.gz
    wget ftp://ftp.sra.ebi.ac.uk/vol1/fastq/SRR572/SRR572651/SRR572651_1.fastq.gz
    wget ftp://ftp.sra.ebi.ac.uk/vol1/fastq/SRR572/SRR572651/SRR572651_2.fastq.gz
    wget ftp://ftp.sra.ebi.ac.uk/vol1/fastq/SRR575/SRR575087/SRR575087_1.fastq.gz
    wget ftp://ftp.sra.ebi.ac.uk/vol1/fastq/SRR575/SRR575087/SRR575087_2.fastq.gz
    wget ftp://ftp.sra.ebi.ac.uk/vol1/fastq/SRR575/SRR575089/SRR575089_1.fastq.gz
    wget ftp://ftp.sra.ebi.ac.uk/vol1/fastq/SRR575/SRR575089/SRR575089_2.fastq.gz
    wget ftp://ftp.sra.ebi.ac.uk/vol1/fastq/SRR828/SRR828416/SRR828416_1.fastq.gz
    wget ftp://ftp.sra.ebi.ac.uk/vol1/fastq/SRR828/SRR828416/SRR828416_2.fastq.gz
    wget ftp://ftp.sra.ebi.ac.uk/vol1/fastq/SRR828/SRR828528/SRR828528_1.fastq.gz
    wget ftp://ftp.sra.ebi.ac.uk/vol1/fastq/SRR828/SRR828528/SRR828528_2.fastq.gz