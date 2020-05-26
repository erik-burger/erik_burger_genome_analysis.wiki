# 07 FastQC trimmed RNA

FastQC is a quality control tool that gives information about NGS data. The result from FastQC can be viewed in more detail in analyses/07_trim_FastQC_RNA. FastQC was run on all the trimmed reads provided and the trimmed reads from 06. 

## SRR6040095 (Aril Musang King)
Starting with the result from the reads that were trimmed by me. As shown in the images below the per base sequence quality is quite good and but the forward reads scored quite poorly on the other tests but it scored better than before the trimming which is good. The reverse reads scored worse on the sequence length distribution test than before the trimming but the per sequence base quality is better which is good. The reason on why the sequence length distribution is worse after the trimming can be du to that the trimming created more smaller fragments than before.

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

## SRR6040092 (Leaf Musang King)
There isn't much to say about this result that hasn't been written before it scored quite good overall compared to the other reads.

### Forward read:
![](https://github.com/erik-burger/erik_burger_genome_analysis/blob/master/analyses/07_trim_FastQC_RNA/SRR6040092/SRR6040092_scaffold_06.1.png?raw=true)
### Reverse read:
![](https://github.com/erik-burger/erik_burger_genome_analysis/blob/master/analyses/07_trim_FastQC_RNA/SRR6040092/SRR6040092_scaffold_06.2.png?raw=true)

## SRR6040093 (Root Musang King)
These results are really good since only one test gave a bad result, the reason of this may be a well performed trimming or just luck during the sequencing.

### Forward read:
![](https://github.com/erik-burger/erik_burger_genome_analysis/blob/master/analyses/07_trim_FastQC_RNA/SRR6040093/SRR6040093_scaffold_06.1.png?raw=true)
### Reverse read:
![](https://github.com/erik-burger/erik_burger_genome_analysis/blob/master/analyses/07_trim_FastQC_RNA/SRR6040093/SRR6040093_scaffold_06.2.png?raw=true)

## SRR6040096 (Stem Musang King)
This result is a bit worse than the previous one but still quite good with a high per base sequence quality and quite few test that scored badly.  

### Forward read:
![](https://github.com/erik-burger/erik_burger_genome_analysis/blob/master/analyses/07_trim_FastQC_RNA/SRR6040096/SRR6040096_scaffold_06.1.png?raw=true)
### Reverse read:
![](https://github.com/erik-burger/erik_burger_genome_analysis/blob/master/analyses/07_trim_FastQC_RNA/SRR6040096/SRR6040096_scaffold_06.2.png?raw=true)

## SRR6156066 (Aril Monthong)
The forward read scored really high in per base sequence quality and the reverse read did also score okay. In the other test nothing stands out compared to before.

### Forward read:
![](https://github.com/erik-burger/erik_burger_genome_analysis/blob/master/analyses/07_trim_FastQC_RNA/SRR6156066/SRR6156066_scaffold_06.1.png?raw=true)
### Reverse read:
![](https://github.com/erik-burger/erik_burger_genome_analysis/blob/master/analyses/07_trim_FastQC_RNA/SRR6156066/SRR6156066_scaffold_06.2.png?raw=true)

## SRR6156067 (Aril Monthong)
Nothing much to say here, quite good result

### Forward read:
![](https://github.com/erik-burger/erik_burger_genome_analysis/blob/master/analyses/07_trim_FastQC_RNA/SRR6156067/SRR6156067_scaffold_06.1.png?raw=true)
### Reverse read:
![](https://github.com/erik-burger/erik_burger_genome_analysis/blob/master/analyses/07_trim_FastQC_RNA/SRR6156067/SRR6156067_scaffold_06.2.png?raw=true)

## SRR6156069 (Aril Monthong)
This result is worse than the other two form Monthong but still the result is not that bad. There are some dips in the per base sequence quality, this can be due to low score in the FASTQ file in that region. 

### Forward read:
![](https://github.com/erik-burger/erik_burger_genome_analysis/blob/master/analyses/07_trim_FastQC_RNA/SRR6156069/SRR6156069_scaffold_06.1.png?raw=true)
### Reverse read:
![](https://github.com/erik-burger/erik_burger_genome_analysis/blob/master/analyses/07_trim_FastQC_RNA/SRR6156069/SRR6156069_scaffold_06.2.png?raw=true)

## General discussion
The reads looks good and the reads that got trimmed by me does not seam to be any worse than the given trimmed reads. However some reads scored bad in some test and it's hard to know if these could have an affect in further analysis so therefore extra cation will be taken with these reads.

# Questions
Some of the questions that apply for FastQC in general are answered in the page 02 FastQC DNA
## How is the quality of your data?
The quality is quite good, the trimming of the reads did improve the overall quality of the data. In some of the tests the reads scored poorly so maybe another trimming with different parameter could be needed, but due to time and the fact that the reads look quite good, these reads will be used in further analyses.

## What can generate the issues you observe in your data? Can these cause any problems during subsequent analyses?
What generates issues is that some bases with low quality score is present and that some adapters may be left from the illumina sequencing. This can lead to that the reads align worse to regions that are the correct places that they should align to and therefore information may be lost or false.