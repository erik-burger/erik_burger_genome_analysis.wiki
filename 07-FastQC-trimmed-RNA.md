# 07 FastQC trimmed RNA

FastQC is a quality control tool that gives information about NGS data. The result from FastQC can be viewed in more detail in analyses/07_trim_FastQC_RNA. FastQC was run on all the trimmed reads provided and the trimmed reads from 06. 

## SRR6040095 (Aril Musang King)
Starting with the result from the reads that were trimmed by me. As shown i the images below the per base sequence quality is quite good and but the forward reads scored quite poorly on the other tests but it scored better than before the trimming which is good. The reverse reads scored worse on the sequence length distribution test than before the trimming but the per sequence base quality is better which is good. The reason on why the sequence length distribution is worse after the trimming can be du to that the trimming created more smaller fragments than before.

### Forward read:
![](https://github.com/erik-burger/erik_burger_genome_analysis/blob/master/analyses/07_trim_FastQC_RNA/SRR6040095/SRR6040095_scaffold_06_forward.png?raw=true)

### Reverse read:
![](https://github.com/erik-burger/erik_burger_genome_analysis/blob/master/analyses/07_trim_FastQC_RNA/SRR6040095/SRR6040095_scaffold_06_reverse.png?raw=true)

## SRR6040094 (Aril Musang King)
The result form the forwards read looked quite good with some warnings given, the same can be said for the reverse reads.

### Forward read: 
![](https://github.com/erik-burger/erik_burger_genome_analysis/blob/master/analyses/07_trim_FastQC_RNA/SRR6040094/SRR6040094_scaffold_06.1.png?raw=true)
### Reverse read:
![](https://github.com/erik-burger/erik_burger_genome_analysis/blob/master/analyses/07_trim_FastQC_RNA/SRR6040094/SRR6040094_scaffold_06.2.png?raw=true)

## SRR6040097 (Aril Musang King)
This result looks really good for both reads with a lot of the test being acceptable. In the reverse reads there is a dip in the per base sequence quality this can be due to a region that scored low in the FASTQ file and that didn't get corrected during the trimming.

### Forward read: 
![](https://github.com/erik-burger/erik_burger_genome_analysis/blob/master/analyses/07_trim_FastQC_RNA/SRR6040097/SRR6040097_scaffold_06.1.png?raw=true)
### Reverse read:
![](https://github.com/erik-burger/erik_burger_genome_analysis/blob/master/analyses/07_trim_FastQC_RNA/SRR6040097/SRR6040097_scaffold_06.2.png?raw=true)