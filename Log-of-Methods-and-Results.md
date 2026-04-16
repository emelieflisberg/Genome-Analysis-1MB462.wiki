This log displays what steps and analyses have been performed, and the results produced.

# FastQC

FastQC was used to quality control the Illumina short reads both before and after the trimming and removal of adaptors and low quality base-calls. 

The raw dataset contained approximately 21.0 million sequences of lengths varying from 30 to 150 base pairs, and with 41 % GC content. The post-trim dataset consisted of approximately 20.6 million reads with lengths between 50 and 150 base pairs, and the GC content remained the same at 41%. 

Nothing looks amiss in the report.

# Trimmomatic

Trimmomatic was run on the Illumina short reads to trim and remove adaptors and low quality base-calls. Both paired and unpaired reads were produced by the softwares, but only the paired reads will be used moving forward. 

As mentioned in section [FastQC](#fastqc), approximately half a million sequences were dropped, mainly short (30 to 50 basepairs) reads.

# Flye



# BWA

# Pilon
