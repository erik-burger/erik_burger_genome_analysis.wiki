# 03 BWA alignment

BWA was used to align the DNA illumina reads to the created assembly of the PacBio reads. BWA mapps shorter divergent reads to a reference genome. In this case the DNA illumina reads were mapped to the assembled genome form 01. BWA outputs a SAM file but to run the pilon assembly in the next step a sorted BAM file is needed. SAMtools was used to to this conversion and sorting.

# Questions (related to SAMtools)

## What is the structure of a SAM file, and how does it relate to a BAM file?
A SAM file can contain a header which contains information that is general for all the sequences. Then a SAM file contains information about all the separate sequences. The information abut the sequences are the name of the template, FLAG (which describes the alignment as an integer number), the name of the reference sequence and a lot more. The BAM file contains the same information as a SAM file but in i more compressed way. This means that SAM is human readable while BAM is not.