This log displays what steps and analyses have been performed, and the results produced.

# Preprocessing of Illumina short reads

The Illumina short reads were paired end, allowing higher accuracy and of alignment and genome assembly.

## FastQC

The software FastQC was used to quality control the Illumina short reads both before and after the trimming and removal of adaptors and low quality base-calls. 

The raw dataset contained approximately 21.0 million sequences of lengths varying from 30 to 150 base pairs, and with 41 % GC content. The post-trim dataset consisted of approximately 20.6 million reads with lengths between 50 and 150 base pairs, and the GC content remained the same at 41%. 

### Quality control of forward Illumina short read

|Pre trimming |Post trimming|
|-------------|-------------|
|<img width="372" height="206" alt="Skärmavbild 2026-05-19 kl  09 28 19" src="https://github.com/user-attachments/assets/05a1927a-6a82-4d2d-80a7-ef69f1fae7de" />||
|||
|||


|||
|||
|||


Nothing looks amiss in the report.

## Trimmomatic

The software Trimmomatic was run on the Illumina short reads to trim and remove adaptors and low quality base-calls. Both paired and unpaired reads were produced by the softwares, but only the paired reads will be used moving forward. 

As mentioned in section [FastQC](##fastqc), approximately half a million sequences were dropped, mainly short (30 to 50 basepairs) reads.

# Assembling chromosome 3

## Flye

The Nanopore long read sequences were assembled using the software Flye. The assembly contains 43 contigs, is of size 17MB, and N50 is approximately 2.7 million.

## BWA

The trimmed paired-end short reads were mapped against the long read assembly using the software BWA-MEM2. The SAM output file was sorted and converted into .bam format with SAMtools, generating one output file containing alignments, and one BAM index file (.bai).

## Pilon

## RepeatMasker
