# FastQC DNA

FastQC is a quality control tool that gives information about NGS data. The result from FastQC can be viewed in more detail in analyses/02_fastQC_illumina_DNA. The data scored really well in most of the thing that FastQC tested this may be due to that the data were trimmed and that it came from DNA and not RNA. FastQC warns a bit about the per base sequence content where it says that the GC content is about 30%-40%. This is probably true since that is around the same GC content that was observed in the assembly of the PacBio reads.

Base sequence quality for forward read:
![](https://github.com/erik-burger/erik_burger_genome_analysis/blob/master/analyses/02_fastQC_illumina_DNA/SRR6058604_scaffold_06.1P.png?raw=true)

Base sequence quality for rewerse read:
![](https://github.com/erik-burger/erik_burger_genome_analysis/blob/master/analyses/02_fastQC_illumina_DNA/SRR6058604_scaffold_06.2P.png?raw=true)

The per base sequency is really high in both reads with a small "dip" in the end. This is to be expected due to the nature of illumina sequencing.

# Questions

## What is the structure of a FASTQ file?
A FASTQ file is a text file which in the top shows information to identify the sequence. Then the nucleotide sequence containing A, T, G, C or N. Below the sequence is the quality score written, these scores are encoded so that the scores can be written as one character. There are different scoring systems that have different characters. (There is one system that uses emojis see https://fastqe.com/ for more info :) )

## How is the quality of the data stored in the FASTQ files? How are paired reads identified?

The quality is stored below the sequence as explained earlier. The paired reads can be identified by the first line of the file which gives information to identify the sequence.

## How is the quality of your data?

The quality of the DNA illumina data is very good. The result can be seen in analyses/02_fastQC_illumina_DNA.

## What can generate the issues you observe in your data? Can these cause any
problems during subsequent analyses?

For this analysis i cant see no issues that could cause problems in further analyses.