# 10 Maker2 annotation
Maker2 is a pipeline for annotating a genome. This is done by training multiple models on the genome, it's transcriptome and also proteomes from other closely related species. To train my models i used the assembled genome from pilon, the transcriptome from SRR6040092 and the proteome from Theobroma Cacao (UP000026915) and Gossypium Australe (UP000325315). My pipeline i written in the file erik_burger_genome_analysis/code/10_Maker2_annotation.md

The number of annotated parts found by this pipeline is 489608. These found parts does not all represents real genes some parts is just where some of the RNA or proteome partly matches with the genome and therefore probably aren't genes. The most interesting results may be the CDS found, in total 11148 CDS were detected in by this pipeline. The number of genes found were only 2648, but when analyzing the annotation using atremis it seams that the genes is a subset of the CDS. The difference though is that the genes contains introns and other gene features that the CDS does not contain. That may be the reason on why fewer genes than CDS are found.

Example of and CDS visualized in artemis:
![](https://github.com/erik-burger/erik_burger_genome_analysis/blob/master/images/CDS_example.png?raw=true)
