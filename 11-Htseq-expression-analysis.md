# 11 Htseq expression analysis
Htseq is a package that is used to handle data form high throughput sequencing analyses. It contains the function htseq-count that can count the number of reads related to a gene. The input is an annotated genome and aligned RNA. The output is a list with gene names based on the annotation and the number of reads detected that matched to the gene. 

# Questions
## What is the distribution of the counts per gene? Are most genes expressed? How many counts would indicate that a gene is expressed?
The distribution varied from 0 to a couple of thousand. Most genes are not expressed. There isn't really a certain number that would indicate that a gene is expressed. What you have to look at is the counts relative to the other counts.