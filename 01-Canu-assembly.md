# Canu

Canu is a program that can do multiple things on raw reads from mostly PabBio and Oxford Nanopore reads. It can do QC, correction, trimming and most importantly assembly. From canu a report file is given which shows data achieved from the differents steps in the canu pipeline. This data is shown in histograms and tables. But since this data is from the intermediate steps it doesn't give much information about the output quality but more about the input quality. To gain more information about the quality output Quast was used. Quast was also used to compare my alignment to the one created in the paper.<br> 
<br>
The full result from Quast can be found in the analysis folder but some important will be discussed here.<br> 
<br>
The N50 score of this assembly is 380820 and the N70 is 24104 this is quite good since that means that there are many quite long contigs in the assembly. When comparing to the assembly from the paper the GC percentage is the same (30.98%) which is good. Something that is a bit troubling is that the total length of the reference  (26551601) is a lot smaller than the one achieved in this assembly (37590953) this is a difference on more than 10 million base pairs. 

# Questions:

## What information can you get from the plots and reports given by the assembler (if you get any)?

The information given by canu shows some histograms that for example displays the distributions of the lengths of the contigs and much other information about the intermediate steps in the analysis such as trimming etc..  

## What intermediate steps generate informative output about the assembly?

The steps that generate information in the report file from canu are: CORRECTION, TRIMMING and UNITIGGING.

## How many contigs do you expect? How many do you obtain?

I hoped to get one contig as they achieved in the paper but I obtained 989

## What is the difference between a ‘contig’ and a ‘unitig’?

The difference between a contig and a unitig is that an uinitg is segment where the are overlapping fragments that  have no conflict namely a segment that is we have very hight confidence in being completely correct while a contig can contain bases that are in conflict. A contig came be made up of segments of unitigs.

## What is the difference between a ‘contig’ and a ‘scaffold’?

A scaffold is a set of contigs that are in the correct order. Therefore is a scaffold longer than a contig and can contain larger gaps.

## What are the k-mers? What k-mer(s) should you use? What are the problems and benefits of choosing a small k-mer? And a big k-mer?

K-mer a sequences of base pairs with length k. The benefits od choosing a small k-mer is 