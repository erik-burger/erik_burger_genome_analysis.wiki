# 10 Maker2 annotation
Maker2 is a pipeline for annotating a genome. This is done by training multiple models on the genome, its transcriptome and also proteomes from other closely related species. To train my models i used the assembled genome from pilon, the transcriptome from SRR6040092 and the proteome from Theobroma Cacao (UP000026915) and Gossypium Australe (UP000325315). My pipeline i written in the file erik_burger_genome_analysis/code/10_Maker2_annotation.md

The number of annotated parts found by this pipeline is 489608. These found parts does not all represents real genes some parts is just where some of the RNA or proteome partly matches with the genome and therefore probably aren't genes. The most interesting results may be the CDS found, in total 11148 CDS were detected in by this pipeline. The number of genes found were only 2648, but when analysing the annotation using atremis it seams that the genes is a subset of the CDS. The difference though is that the genes contains introns and other gene features that the CDS does not contain. That may be the reason on why fewer genes than CDS are found.

Example of and CDS visualized in artemis:
![](https://github.com/erik-burger/erik_burger_genome_analysis/blob/master/images/CDS_example.png?raw=true)

# Questions
## What types of features are detected by the software? Which ones are more reliable a priori?
The features that are detected are genes. This is because the input that is given to train on is mostly protein or transcriptome. The most reliable ones are the CDS since they are somehow based un the underlying results from the annotation.  

## How many features of each kind are detected in your contigs? Do you detect the same number of features as the authors? How do they differ?
As named earlier, 11148 CDS were detected and 2648 genes. They do in most cases overlap in the genome so therefore can the genes be viewed as a subset of the CDS. The authors identified 45335 gene models while i found 11148. The reason on why i found fewer genes is that i worked with only a part of the data that the authors used. 

## Why is it more difficult to do the functional annotation in eukaryotic genomes?
It is more difficult to annotate eukaryotic genomes since their genes contains introns which makes it much harder to both match transcriptome data to the genome and to handle different splice variants.

## How many genes are annotated as ‘hypothetical protein’? Why is that so? How
would you tackle that problem?
Since my annotation pipeline doesn't annotate hypothetical proteins i can't answer this question.

## How can you evaluate the quality of the obtained functional annotation?
You can align the transcriptome to the genome and se if you have a lot of certain matches on the annotated genes. Then they are probably correct.

## How comparable are the results obtained from two different structural annotation softwares?
If you compare two annotations form two different softwares you can be more certain on the result are the same in both annotations. 