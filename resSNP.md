Want to characterize frequency of mutations in known or putative Pv and Pf drug resistance genes in our Pv cohort and in Pf CP2.

These are the _P. vivax_ genes we want to look at:

| Name | ID | Chr | Start | End | +/- |
|:-:|:-:|:-:|:-:|:-:|:-:|
| _pvkelch_ | PVX_083080 | Pv_Sal1_chr12 | 447729 | 449867 | + |
| _pvcrt_ | PVX_087980  | Pv_Sal1_chr01 | 330260 | 334540 | + |
| _pvmdr1_ | PVX_080100 | Pv_Sal1_chr10 | 361701 | 366095 | - |
| _pvmdr2_ | PVX_118100 | Pv_Sal1_chr12 | 2412009  | 2416826 | + |
| _pvmrp1_ | PVX_097025 | Pv_Sal1_chr02 | 153642 | 158822 | - |
| _abcb7_ | PVX_084521 | Pv_Sal1_chr13 | 385659 | 389101 | - |
| _dhfr_ | PVX_089950 | Pv_Sal1_chr05 | 964590 | 966464 | + |
| _dhps_ | PVX_123230 | Pv_Sal1_chr14 | 1256701 | 1259581 | - |

And these are the _P. falciparum_ genes we want to look at:

| Name | ID | Chr | Start | End | +/- |
|:-:|:-:|:-:|:-:|:-:|:-:|
|_kelch K13_|PF3D7_1343700|Pf3D7_13_v3|1724817|1726997|-|
|_pfcrt_|PF3D7_0709000|Pf3D7_07_v3|403222|406317|+|
|_pfmdr1_|PF3D7_0523000|Pf3D7_05_v3|957890|962149|+|
|_pfmdr2_|PF3D7_1447900|Pf3D7_14_v3|1954601|1957675|-|
|_pfmrp1_|PF3D7_0112200|Pf3D7_01_v3|464726|470194|+|
|_pfdhps_|PF3D7_0810800|Pf3D7_08_v3|548200|550616|+|
|_pfdhfr_|PF3D7_0417200|Pf3D7_04_v3|748088|749914|+|

Then make these into BED files, intersect with the appropriate VCF files, and run snpEff.