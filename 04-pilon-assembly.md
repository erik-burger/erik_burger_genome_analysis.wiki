# 04 pilon assembly

Pilon is a tool that is used to improve assemblies by adding additional low divergent reads. The inputs are a FASTA file with the assembly that shall be improved and a BAM file containing reads aligned to the FASTA file. The result of the assembly was analyzed using Quast and and mummerplot by comparing this result with the assembly that the authors of the paper did. 

There were small changes after this analysis compared to before. The N50 value is almost the same as before but with a slight decrease from 380820 to 380517, the same is for the N70 value with a change from 24104 to 24056. This decrease may  be due to some trimming made by pilon that shorten the contigs. Pilon has also the ability to open gaps where it seams needed, so that could also have an effect on the N50 and N75 values. The assembly is almost completely unchanged, the biggest difference between the two assemblies is the change in number of misassemblies. The mismatches per 100 kbp changed from 349.80 to 304.77 which is a decrease by ≈ 13%. The GC content is 30.98% which is the same as before and also equal to the GC content of the assembly fro the paper.

Result from mummerplot:
![](https://github.com/erik-burger/erik_burger_genome_analysis/blob/master/analyses/04_pilon_assembly/mummer_pilon_assesment.png?raw=true)

The plot looks very similar to previously, but it seams to be a bit fewer points in the plot. This can be due to that some missasemblies has been corrected and therefore doesn't match falsely with the reference genome. Otherwise no big change is to be observed, the diagonal is still there and the cluttered part is still present (tis was all discussed in 01 Canu assembly).

# Questions 
The general questions are answered in 01 Canu assembly

## What information can you get from the plots and reports given by the assembler (if you get any)?
The assembler doesn't give that information.
## What intermediate steps generate informative output about the assembly?
No intermediate steps generate informative output.
## How many contigs do you expect? How many do you obtain?
I expected to get fewer contigs that before but got the same amount, this shows that the reason for why the N50 and N70 value was lower was more likely due to trimming that of gap opening.
## In the pilon assembly there are only A,T,G and G. There could have been an N which means that there is a base there but we are not sure which.