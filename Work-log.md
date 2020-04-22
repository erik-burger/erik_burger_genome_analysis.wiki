# Work log Erik Bürger

### 2020-03-30 
Finished the project plan and made soft links from the original data to my folders. Ran canu on the raw data from pacbio.

### 2020-03-31
Ran canu on the raw data from pacbio also ran fastQC on the trimmed DNA reads from illumina.

### 2020-04-03
Aligned the illumina DNA reads to the assembled sequence from canu using BWA and converted the output file (SAM) to a BAM file. Also started reading up about how to run pilon.

### 2020-17-03
Sorted and indexed the aligned illumina reads using samtools. Used the result to improve the assembly from canu using pilon. Also ran FastQC on the untrimmed transcriptome illumina reads 

### 2020-21-03
Ran Trimmomatic on the untrimmed RNA reads

### 2020-22-03
Ran multiQC on the fastQC result from the DNA  
