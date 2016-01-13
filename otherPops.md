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
* And now Jane Carlton and company have uploaded 175 _P. vivax_ genomes to SRA, [link here](http://www.ncbi.nlm.nih.gov/bioproject/240534). Of these, maybe 164 of the genomes are actually available. To get these, I downloaded the SRAToolkit, and dumped the binaries in my `~/bin` directory. NCBI/SRA are such a pain to get data from... may have to use `python` package `BeautifulSoup` to parse the webpages and get the data...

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

Make symlinks to all my files. Rename:

* Neafsey -> 2012-09-01, when their Nature Genetics paper was published
* Chan -> 2012-09-06, when their PLoS NTD paper was published
* Carlton -> 2015-01-01, roughly when I found out about their dataset
* Miotto -> 2013-04-28, when their Nature Genetics paper was published

Unfortunately, the quality encoding in the FASTQ fiels from Chan is all messed up (according to `fastqc` the quality encoding of our fastqs and Neafsey's fastqs is Sanger, while Chan uses Illumina 1.5). This plays havoc with `RealignerTargetCreator` and `IndelRealigner` steps of GATK, causing the whole snakeprocess to crash. To fix this, I downloaded and compiled `seqtk` on Kure using [these instructions](http://ged.msu.edu/angus/tutorials-2013/seqtk_tools.html). Next, convert to Sanger encoding:

    for name in `ls | grep "_1" | sed 's/_1.fastq.gz//'`
    do
    
    bsub bash -c "seqtk seq -Q 64 -V $name_1.fastq.gz > $name_1.sanger.fastq"
    bsub bash -c "seqtk seq -Q 64 -V $name_2.fastq.gz > $name_2.sanger.fastq"
        # The "bash -c" is necessary since this is just a bash command with a redirect
    
    done

For the Miotto genomes, see the Rmd document I pushed to extraPops folder on KURE and github.

#####2016-01-13
Need to get **Conway's 100 Guinea Genomes** so I can try out nSL methods on them. I started out with a list of ERS IDs, found [here](http://mbe.oxfordjournals.org/content/suppl/2014/03/17/msu106.DC1/Supplementary_Tables_S1-S2_S4-S7.pdf). Kept just the accessions and called it `guinea_accessions.txt`. Also downloaded a table of metadata for this project (and others), which includes a column for ERS IDs and a column for FASTQ links, found [here](http://www.ebi.ac.uk/ena/data/warehouse/filereport?accession=ERP000190&result=read_run&fields=study_accession,secondary_study_accession,sample_accession,secondary_sample_accession,experiment_accession,run_accession,tax_id,scientific_name,instrument_model,library_layout,fastq_ftp,submitted_ftp,cram_index_ftp&download=txt) and called `ERP000190.txt`. Then ran the following in R:

```
data <- read.table("ERP000190.txt", header = TRUE) # read in metadata
ers <- read.table("guinea_accessions.txt") # read in ERS numbers we care about
guinea <- data[data$secondary_sample_accession %in% ers$V1,] # intersect
write.table(guinea, file = "out.txt") # write results
```

Then make a list of the 100 R1 and 100 R2 links, call it `guinea_pointers.txt` and download it on desktop computer using:

```
for pointer in `cat guinea_pointers.txt`
do
ascp -QT -l 300m -i /home/christian/.aspera/connect/etc/asperaweb_id_dsa.openssh era-fasp@fasp.sra.ebi.ac.uk:$pointer fastq/
done
``` 

