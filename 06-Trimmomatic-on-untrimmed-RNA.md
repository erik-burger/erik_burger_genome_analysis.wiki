# 06 Trimmomatic on untrimmed RNA
Trimmomatic is a tool that trims and crops FASTQ data and can also remove adapter. I can be run on both singe end and pair end reads. I this analysis pair end reads were selected since the data were pair end reads. The parameters chosen were LEADING:3 TRAILING:3 SLIDINGWINDOW:4:15 MINLEN:36 an explanation of these parameters will be provided in the questions section. The tool was used on the untrimmed data with run-id SRR6040095. The result was then analysed using FastQC, more on that in 07 FastQC trimmed RNA.

# Questions 
## How many reads have been discarded after trimming?
Of the read pairs did 99,96% survive which means that 0.04% were discarded. And for the forward unpaired reads did 0.01% (171) survive and for the reverse unpaired did 0.03% (864) survive.

## How can this affect your future analyses and results?
That some reads have been remove means that we may have lost some sequences that could give us interesting information, but due to their low quality they were removed.

## How is the quality of your data after trimming?
The quality got a lot better for the forward and the reverse read stayed almost the same as before with some improvements. The quality of the data after the trimming will be discussed more in 07 FastQC trimmed RNA. 

## What do the LEADING, TRAILING and SLIDINGWINDOW options do?
LEADING checks the beginning of the strands and has a limit score that a base must exceed to be kept in the read. 
TRAINLING does the same thing as LEADING but checks from the end of the read
SLIDINGWINDOW checks a segment of the read and look at the quality sore of all the bases inside that segment. If the segment doesn't exceed the threshold the segments is removed.
