#  Introduction

This project will replicate some of the bioinformatics analyses presented in the paper _Chromosome-level genome assembly of_ Niphotrichum japonicum _provides new insights into heat stress responses in mosses_ by Zhou et al (2023). The aim is to assemble chromosome 3 of the _N. japonicum_ genome to determine the genomic characteristics of its heat stress resilience.

##  Goals

+ Assemble chromosome 3 of the _N. japonicum_ genome
+ Annotate the assembled chromosome
+ Perform a differential expression analysis

#   Type of sample and data

The plant material sample of the study organism _N. japonicum_ was collected as wild gametophyte tissue, from which DNA and RNA was extracted after heat stress treatments. This project will use Nanopore long read sequencing data, Illumina short read paired end sequencing data, and RNA-seq data.

#   Analysis and softwares

## Preprocessing

This project will use the FastQC software to quality check the sequencing reads. Trimming and removal of adaptors and low quality base-calls from the reads will be done using Trimmomatic.

## Genome assembly

The chromosome will be assembled using a the Nanopore long read sequencing data and the Illumina short read sequencing data. To produce the overall structure of the genome, the long read assembly will be created with Flye. The long read assembly will be polished with Illumina short reads by first using the BWA software to map the short reads against the long read assembly, and then using the Pilon software to identify and correct inconsistencies between the input short-reads and the mapped long-reads. 

## Assembly Masking

The software RepeatMasker will be used to detect and mask repeats and low complexity regions by screening the assembly.

## RNA mapping

STAR will be used to compare the assembled genome with the RNA seq reads, which works by identifying splice-junctions between fusion reads and exons. 

## Evaluation

The assembly will be evaluated using the softwares BUSCO and QUAST, which based on evolutionary conserved genes assesses the completeness of the genome assembly, and evaluates the quality of a generated assembly, respectively. 

## Annotation

The assembly will be structurally and functionally annotated using BRAKER3 and EggNOGmapper respectively.

## Read counting

To enable differential expression analysis, expression levels need to be quantified. This will be done by using the software featureCounts/htseq to count the number of reads mapping to different genomic features.

## Differential expression analysis

The differential expression analysis will be performed using DESeq2, an R package testing for differential expression. 

# Timeframe

|Start Date|Deadline|Process/Analysis|Type|Purpose|Software|Running Time|
|----------|----------|----------|----------|----------|----------|--------|
|7/4|10/4|Project plan|NA|Create overview and timeline|NA|NA|
|10/4|15/4|Reads Quality Control|Illumina|Check quality of short reads|FastQC|~30 min|
|10/4|15/4|Reads Preprocessing|Illumina|Trim and remove adaptors and low quality base-calls|Trimmomatic|~2 h (1 core)|
|10/4|15/4|Reads Quality Control|Illumina|Check quality of short reads|FastQC|~30 min|
|10/4|15/4|DNA Assembly|Nanopore|Assemble long read contigs|Flye|~60 h (1 core)|
|15/4|16/4|Mapping|Long-read assembly|Map short reads against long read assembly|BWA|~2 h (2 cores)|
|16/4|21/4|DNA assembly|Illumina|Polish long read assembly|Pilon|~25 h (2 cores, including read mapping)|
|21/4|24/4|DNA Assembly|Polished Genome Assembly|Detect repeats and low complexity regions|RepeatMasker|~12 h (2 cores)|
|24/4|28/4|Mapping|RNA-seq|Map RNA-seq against genome assembly|STAR|~1 h (8 cores)|
|24/4|28/4|Assembly Evaluation|Polished Assembly|Assesses genome assembly completeness|BUSCO|NA|
|24/4|28/4|Assembly Evaluation|Polished Assembly|Evaluates quality of assembly|QUAST|~15 min (1 core)|
|28/4|5/5|Annotation|Genome Assembly|Structural annotation of genome|Braker3|~32 h (1 core)|
|5/5|8/5|Annotation|Genome Assembly|Functional annotation of genome|EggNOGmapper|~22 h (1 core)|
|8/5|13/5|Differential Expression|RNA-seq map|Quantify expression levels|featureCounts|~18 h per 6 RNA samples (1 core)|
|13/5|19/5|Differential Expression|Quantified expression levels|Differential expression analysis|DESeq2|~10 min|
|19/5|22/5|Update and polish wiki|NA|NA|NA|NA|
|26/5|26/5|Project presentation|NA|NA|NA|NA|


# Data Management Plan

The working directory will contain three folders: Data, Code and Analysis. The Data folder will contain both raw data and data produced during analyses. The Code folder will store all scripts used. The Analysis folder will contain the different analyses.

Files will have descriptive file names. Each folder will contain a README file describing the contents of the folder.

GitHub will be used as version control system for the code.