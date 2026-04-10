* Introduction
This project will replicate some of the bioinformatics analyses presented in the paper Chromosome-level genome assembly of Niphotrichum japonicum provides new insights into heat stress responses in mosses by Zhou et al (2023). The aim is to assemble a chromosome of the Niphotrichum japonicum genome to determine the genomic characteristics of its heat stress resilience.
** Goals
+ Assemble a chromosome of the Niphotrichum japonicum genome
+ Annotate the assembled chromosome
+ Perform a differential expression analysis
* Type of sample and data
The plant material sample of the study organism N. japonicum was collected as wild gametophyte tissue, from which DNA and RNA was extracted after heat stress treatments. This project will use Nanopore long read sequencing data, Illumina short read sequencing data, and RNA-seq data.
* Analysis and softwares
** Workflow
** Preprocessing
This project will use the FastQC software to quality check the sequencing reads, and trimming will be done using Trimmomatic.
** Genome assembly
** Evaluation
** Annotation
** Differential expression analysis
* Timeframe

|Start Date|Deadline|Process/Analysis|Type|Purpose|Software|Running Time|
|7/4|10/4|Project plan||NA|NA|NA|
|10/4|15/4|Reads Quality Control|Illumina|Check quality of short reads|FastQC|~10 min|
|10/4|15/4|Reads Preprocessing|Illumina|Trim and remove adaptors|Trimmomatic|~50 min per file (1 core)|
|10/4|15/4|Reads Quality Control|Illumina|Check quality of short reads|FastQC|~10 min|
|15/4||DNA Assembly|Nanopore|Assemble long read contigs|||
|||DNA assembly|Illumina||||
|||DNA assembly|||||
|||Assembly Evaluation|||||


Data management plan

