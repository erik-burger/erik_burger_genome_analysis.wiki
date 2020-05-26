# Work log Erik Bürger

### 2020-03-30 
Finished the project plan and made soft links from the original data to my folders. Ran canu on the raw data from pacbio.

### 2020-03-31
Ran canu on the raw data from pacbio also ran fastQC on the trimmed DNA reads from illumina.

### 2020-04-03
Aligned the illumina DNA reads to the assembled sequence from canu using BWA and converted the output file (SAM) to a BAM file. Also started reading up about how to run pilon.

### 2020-04-17
Sorted and indexed the aligned illumina reads using samtools. Used the result to improve the assembly from canu using pilon. Also ran FastQC on the untrimmed transcriptome illumina reads 

### 2020-04-21
Ran Trimmomatic on the untrimmed RNA reads

### 2020-03-22
Ran multiQC on the fastQC result from the DNA  

### 2020-04-23
Trying to run tophat, but later changed to trying to run STAR

### 2020-04-27
Successfully ran STAR after a lot of trial and error.

### 2020-04-28 
Ran Trinity, read up on pipelines to run MAKER2 and found and downloaded proteome data for related species (Theobroma cacao and Gossypium australe).

### 2020-04-29
Started running the the Maker2 pipeline (step 1).

### 2020-05-04
Continued with the maker2 pipeline

### 2020-05-05
Continued with the maker2 pipeline (had to stop due to maintenance on rackham the folowing day)

### 2020-05-07
Wiki work

### 2020-05-08
Wiki work

### 2020-05-11
Wiki work

### 2020-05-12
Wiki work

### 2020-05-13 - 2020-05-26
Htseq, Deseq2, final analysis and wiki work