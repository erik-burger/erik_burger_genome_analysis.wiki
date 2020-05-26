# Canu

Canu is a program that can do multiple things on raw reads from mostly PabBio and Oxford Nanopore reads. It can do QC, correction, trimming and most importantly assembly. From canu a report file is given which shows data achieved from the different steps in the canu pipeline. This data is shown in histograms and tables. But since this data is from the intermediate steps it doesn't give much information about the output quality but more about the input quality. To gain more information about the quality output Quast was used. Quast was also used to compare my assembly to the one created in the paper. Mummerplot was also used to compare my sequence to the one derived form the paper.<br> 
<br>
The full result from Quast can be found in the analyses/01_canu_pacbio_assembly/ folder but some interesting results will be discussed here.<br> 
<br>
The N50 score of this assembly is 380820 and the N70 is 24104 this is quite good since that means that there are many quite long contigs in the assembly. When comparing to the assembly from the paper the GC percentage is the same (30.98%) which is good. Something that is a bit troubling is that the total length of the reference  (26551601) is a lot smaller than the one achieved in this assembly (37590953) this is a difference on more than 10 million base pairs. This can be due to that the quality threshold for accepting a sequence is lower in our analysis that in the analysis made in the paper, therefore more DNA is collected. Another reason can be that the data from the paper as gone through more steps of trimming and therefore is shorter, more about this later.

Result from mummerplot:
![](https://github.com/erik-burger/erik_burger_genome_analysis/blob/master/analyses/01_canu_pacbio_assembly/mummer_canu_assesment.png?raw=true)

In the plot my assembled contigs is shown on the y-axis and the reference on the x-axis, the red dots resembles a complement match while the blue dots represent a reverse complement match. We can se the diagonal line that shows that there are sequences that line up as the reference sequence. This is good since it proves that my result is somewhat similar to the result achieved in the paper. But in the top of the plot a there is a lot of dots in no obviously structured way. This can be due to that there are more contigs in my assembly. The reason for this can depend on multiple things. One theory could be that the threshold for accepting a contig was lower during my assembly which would lead to more accepted contigs. Another theory that also is possible is that the assembly in the paper has gone through a lot more steps which could have pruned the number of contigs and therefore less is achieved in the end.

# Questions:

## What information can you get from the plots and reports given by the assembler (if you get any)?

The information given by canu shows some histograms that for example displays the distributions of the lengths of the contigs and much other information about the intermediate steps in the analysis such as trimming etc..  

## What intermediate steps generate informative output about the assembly?

The steps that generate information in the report file from canu are: CORRECTION, TRIMMING and UNITIGGING.

## How many contigs do you expect? How many do you obtain?

I hoped to get as as many contigs as there are chromosomes in durain, but since that isn't realistic i expected to get more than that. In total i obtained 989 contigs which is more than i thought.

## What is the difference between a ‘contig’ and a ‘unitig’?

The difference between a contig and a unitig is that an uinitg is segment where the are overlapping fragments that  have no conflict namely a segment that is we have very hight confidence in being completely correct while a contig can contain bases that are in conflict. A contig can be made up of segments of unitigs.

## What is the difference between a ‘contig’ and a ‘scaffold’?

A scaffold is a set of contigs that are in the correct order. Therefore is a scaffold longer than a contig and can contain larger gaps.

## What are the k-mers? What k-mer(s) should you use? What are the problems and benefits of choosing a small k-mer? And a big k-mer?

K-mer a sequences of base pairs with length k. The benefits of choosing a small k-mer is that you are more sure to create overlap between the k-mer that will then allow you to create the de bruijn graph. Another benefit is that there will be fewer k-mer to store since less combinations will be possible to make. A problem with small k-mers is that they can overlap too much and make the de bruijn graph hard or impossible to solve. A example where this is really important is in repetitive regions but it can also be the case in other regions if the k is to small. the benefit of a big k-mer is that it can handle these repetitive regions really well since it can "reach" over them. Longer k-mer can also make the de bruijn graph easier to solve since it will have fewer options on how to traverse the graph. The storage of these k-mer can be a problem since there will be a lot of different combinations and that will take a lot of space. Another problem is that the k-mer can be too long so that there is no overlap between the vertices and the de bruijn graph wont be solvable.

## Some assemblers can include a read-correction step before doing the assembly. What is this step doing?

This step takes bases with low sequence quality and try to look for overlaps that can elevate the quality.

## How different do different assemblers perform for the same data?

They can do very different since the algorithms and parameters can be different.

## Can you see any other letter apart from AGTC in your assembly? If so, what are those?

In the canu assembly there are only A,T,G and G. There could have been an N which means that there is a base there but we are not sure which. 