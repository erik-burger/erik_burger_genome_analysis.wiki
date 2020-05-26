# 09 trinity assembly
The trinity assembly consists of three processes named _Inchworm_, _Chrysalis_ and _Butterfly_. The _inchworm_ process assembles the reads into contigs. The _Chrysalis_ cluster these contigs and creates a de Bruijn graph for every cluster. These cluster will contain sequences that overlaps between multiple genes and isoforms of genes. The _Butterfly_ process separate these genes within clusters and  finds all isoforms of the genes. Basically you can say that _Butterfly_ untangles the clusters.   
 
The trinity assembly was only done on the reads from the sample from a leaf with run id SRR6040092 since that scored well when analysed using FastQC. I also hypothesized that it will help to find a lot of genes that are present in the other parts of the plant such as the stem and aril. The assembly was done to be used in the annotation on of the genome.

 