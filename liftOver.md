Miotto in his Nature Genetics paper provides [SNP allele counts](http://www.nature.com/ng/journal/v45/n6/extref/ng.2624-S3.xlsx) that define each of his subgroups. Unfortunately, the coordinates in this table are based on the v2 genome (I think; it's v5.5), while ours are based on the v3 genome (v13.0). Talked to Susanne at PlasmoDB and she said there's not a great way of converting between these coordinates within PlasmoDB, but she suggested I perform a "liftover" of coordinates from v2 to v3. Generating the "chain file" needed for this can be complicated, but I found that the group from Sanger has already done this and made it available on their [website](http://informatics.malariagen.net/2013/02/25/migrating-from-p-falciparum-reference-genome-3d7-version-2-to-version-3/). Downloaded the chain file, grabbed the pre-compiled executable (for a Ubuntu 12.xx environment) and had to install `sudo apt-get install libmysqlclient-dev` on my laptop.

Once I got this up and running, I ran the example provided on the website, and it gave the expected results:

    ./liftOver test.bed 2to3.liftOver test.v3.bed test.v3.unmapped

```
christian@t450s:~/Desktop/liftover$ ./liftOver mytest-s3+1.bed 2to3.liftOver newFileS3+1 newUnmapS3+1
Reading liftover chains
Mapping coordinates
christian@t450s:~/Desktop/liftover$ cat newFile
Pf3D7_07_v3	403620	403621	crt
