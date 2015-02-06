PopGenome on [CRAN](http://cran.r-project.org/web/packages/PopGenome/index.html)  
PopGenome [manual](http://cran.r-project.org/web/packages/PopGenome/PopGenome.pdf)  
PopGenome [vignettes](http://cran.r-project.org/web/packages/PopGenome/vignettes/An_introduction_to_the_PopGenome_package.pdf)  
PopGenome [paper](http://mbe.oxfordjournals.org/content/31/7/1929.full)


To run `ms` and `msms`, we need to put the executable/folder in our workspace. For `ms`, download the `ms` source code [here](http://home.uchicago.edu/rhudson1/source/mksamples.html), upload to Kure, and compile using `gcc -o ms ms.c streec.c rand1.c -lm`. Finally, take the `ms` executable and put it in the PopGenome folder. 