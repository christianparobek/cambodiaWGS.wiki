We can use Fws to assess the multiplicity of infection from _P. falciparum_ and _P. vivax_ whole-genome data. For more info on Fws, see [here](http://www.nature.com/nature/journal/v487/n7407/full/nature11174.html).

Because the Fws metric was introduced without an associated tool for calculating it, I had to program it myself in `R`.

An initial look at our _P. falciparum_ and _P. vivax_ genomes (post depth filtering and quality filtering, but still haven't received our last batch of _P. falciparum_ genome data) reveals that P. vivax infections are much more complex than P. falciparum infections, with only 7/41 multiclonal _P.falciparum_ infections and ~40/69 _P. vivax_ infections... and remember we purposfully chose MOI=1 _P. vivax_ infections as much as possible to WGS at the outset of this project.

This big difference could perhaps be due to two things: 

1. **Decreased read depth in the _P. falciparum_ samples compared to the _P. vivax_ samples?** Need to test this... is there a correlation between sample coverage and Fws? It looks like there is not a correlation at all between read depth and coverage. _UPDATE: I bootstrapped over SNPs to solve this. Conclusions stood up._
2. **Most _P. falciparum_ variants that pass filter fall in genes, which is not as much the case for _P. vivax_?** While _P. falciparum_ is enriched for coverage over exons and depleted for coverage over non-coding regions, this effect is roughly seen even when you just examine the non-coding regions.

How could I test these hypotheses?

