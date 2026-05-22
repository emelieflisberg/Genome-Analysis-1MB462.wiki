This page displays what steps and analyses have been performed, and the results produced.

# 1 Preprocessing 

## 1.1 Illumina short reads

The Illumina short reads were paired end, allowing higher accuracy of alignment and genome assembly.

### 1.1.1 Trimming

The software Trimmomatic was run on the Illumina short reads to trim and remove adaptors and low quality base-calls. Both paired and unpaired reads were produced by the softwares, but only the paired reads will be used moving forward. 

Bases at the start and at the end of the read were trimmed if their quality score was below 20. If the average quality dropped below 15 in a sliding window of size 4, the read was trimmed from that point onward. Lastly, all reads shorter than 50 basepairs were discarded

### 1.1.2 Quality control

The software FastQC was used to quality control the Illumina short reads both before and after the trimming and removal of adaptors and low quality base-calls.  

#### 1.1.2.1 Quality control of forward Illumina short read

An overview and comparison of the reports of the raw and trimmed forward reads can be seen in the following figures in Table 1. Although the report of the raw reads indicated the dataset was of high quality, the short reads were trimmed to further improve alignment and polishing steps.

_Table 1: Overview and comparison of the reports of the raw and trimmed forward reads._
|Pre trimming |Post trimming|
|-------------|-------------|
|<img width="372" height="206" alt="Skärmavbild 2026-05-19 kl  09 28 19" src="https://github.com/user-attachments/assets/05a1927a-6a82-4d2d-80a7-ef69f1fae7de" />|<img width="451" height="198" alt="Skärmavbild 2026-05-19 kl  09 29 32" src="https://github.com/user-attachments/assets/36881d96-600f-466f-a1f4-066fa86e2bb3" />|
|<img width="438" height="323" alt="Skärmavbild 2026-05-19 kl  09 29 59" src="https://github.com/user-attachments/assets/4b840b56-4188-4aef-a03d-f6292f76f26f" />|<img width="447" height="325" alt="Skärmavbild 2026-05-19 kl  09 30 24" src="https://github.com/user-attachments/assets/58b7be3f-8aaa-4866-83c3-e22d083d4702" />|
|<img width="434" height="331" alt="Skärmavbild 2026-05-19 kl  09 31 28" src="https://github.com/user-attachments/assets/0d198bd4-57b0-4b13-ad42-b04e0bedd631" />|<img width="431" height="325" alt="Skärmavbild 2026-05-19 kl  09 31 52" src="https://github.com/user-attachments/assets/337c3c4d-66cc-4c85-aaf0-417b189671bc" />|
|<img width="441" height="326" alt="Skärmavbild 2026-05-19 kl  09 32 29" src="https://github.com/user-attachments/assets/a8414639-ca64-4077-9ff4-7660d5a8acce" />|<img width="437" height="326" alt="Skärmavbild 2026-05-19 kl  09 32 54" src="https://github.com/user-attachments/assets/8c57d2b9-a84c-4e9b-be59-663e61857668" />|
|<img width="437" height="327" alt="Skärmavbild 2026-05-19 kl  09 33 13" src="https://github.com/user-attachments/assets/63df11d6-fa69-4e82-a172-f03d08fb019e" />|<img width="426" height="328" alt="Skärmavbild 2026-05-19 kl  09 33 35" src="https://github.com/user-attachments/assets/5fcfd561-0f20-45b2-ba58-4fd2984ce69a" />|

The raw dataset contained 20,979,851 sequences of lengths varying from 30 to 150 base pairs, and with 41 % GC content. The trimmed dataset consisted of 20,554,853 reads with lengths between 50 and 150 base pairs, meaning a total of approximately half a million reads were removed, mainly reads shorter than 50 basepairs. The post-trim GC content remained the same at 41 %.

Furthermore, the report of the raw reads warned about the following: 
- An imbalance in the nucleotide composition by more than 10%, but less than 20%.
- An uneven distribution of sequence lengths, where most sequences were longer than 140 base pairs.
- Presence of sequence duplications of more than 20%.

These warnings remained in the post trim report.

#### 1.1.2.2 Quality control of reverse Illumina short read

An overview and comparison of the reports of the raw and trimmed reverse reads can be seen in the following images in Table 2. Similar to the raw forward reads, the raw reverse reads indicated a high quality dataset, but the reverse reads were still trimmed, for the same reason as mentioned earlier.

_Table 2: Overview and comparison of the reports of the raw and trimmed reverse reads._
|Pre trimming |Post trimming|
|-------------|-------------|
|<img width="373" height="196" alt="Skärmavbild 2026-05-19 kl  09 34 36" src="https://github.com/user-attachments/assets/4fef33ad-9a8b-4bed-a9e3-841a54b43f62" />|<img width="449" height="192" alt="Skärmavbild 2026-05-19 kl  09 35 10" src="https://github.com/user-attachments/assets/463c3591-94c0-43b6-a278-dec8ba3a014a" />|
|<img width="429" height="325" alt="Skärmavbild 2026-05-19 kl  09 34 52" src="https://github.com/user-attachments/assets/ee8c2e8a-a6a1-4c3c-9f64-93a6806a4b8b" />|<img width="436" height="326" alt="Skärmavbild 2026-05-19 kl  09 35 22" src="https://github.com/user-attachments/assets/160f6c9a-9721-4c69-8256-19cc6b4c8303" />|
|<img width="436" height="329" alt="Skärmavbild 2026-05-19 kl  09 36 31" src="https://github.com/user-attachments/assets/e02c5a0e-37c1-45ad-b929-f0adb7a49f47" />|<img width="442" height="335" alt="Skärmavbild 2026-05-19 kl  09 35 48" src="https://github.com/user-attachments/assets/edfef10b-73f2-4ae8-ba3a-e763a565eee1" />|
|<img width="449" height="331" alt="Skärmavbild 2026-05-19 kl  09 36 46" src="https://github.com/user-attachments/assets/40487895-f638-4bf0-853c-25f0cc824ab5" />|<img width="460" height="335" alt="Skärmavbild 2026-05-19 kl  09 35 59" src="https://github.com/user-attachments/assets/f5b80b5d-8342-46e0-bf2d-149d0084a435" />|
|<img width="436" height="344" alt="Skärmavbild 2026-05-19 kl  09 36 57" src="https://github.com/user-attachments/assets/7bb147f9-db31-496a-a74e-7da4ebf18423" />|<img width="430" height="331" alt="Skärmavbild 2026-05-19 kl  09 36 10" src="https://github.com/user-attachments/assets/8036456d-2a45-46cc-9436-d8065e5af23a" />|

The reports of the raw and trimmed reverse short reads were similar to those of the forwards short reads, with exactly the same number of sequences, length of sequences, and GC content. The same warnings were also flagged.

## 1.2 RNA-seq

This project used six RNA seq samples, three of which were samples from exposure to heat stress, and the other were three controls from regular growth conditions. The RNA seq reads were paired end, resulting in a total of twelve read files, and allowing higher accuracy of alignment.

### 1.2.1 Trimming

The software Trimmomatic was run on the RNA seq forward and reverse reads to trim and remove adaptors and low quality base-calls. Both paired and unpaired reads were produced by the softwares, but only the paired reads will be used moving forward. 

Bases at the start and at the end of the read were trimmed if their quality score was below 20. If the average quality dropped below 15 in a sliding window of size 4, the read was trimmed from that point onward. Lastly, all reads shorter than 50 basepairs were discarded

### 1.2.2 Quality control

The software FastQC was used to quality control the RNA seq reads both before and after the trimming and removal of adaptors and low quality base-calls.  

An overview and comparison of the per base sequence quality of the raw and trimmed RNA reads is displayed in the following images in table 3. Although the report of the raw reads indicated the dataset was of high quality, the short reads were trimmed to further improve alignment and polishing steps.

_Table 3: Overview and comparison of the per base sequence quality of the raw and trimmed RNA-seq reads._
|Sample|Raw|Trimmed|
|---|---|---|
|Heat treated 1 forward|<img width="434" height="324" alt="Skärmavbild 2026-05-21 kl  22 13 28" src="https://github.com/user-attachments/assets/cd654a86-a661-4805-8231-4b832d0987f9" />|<img width="430" height="326" alt="Skärmavbild 2026-05-21 kl  22 13 07" src="https://github.com/user-attachments/assets/89cafc67-3704-4c43-8a46-5fa215e6bd33" />|
|Heat treated 1 reverse|<img width="431" height="331" alt="Skärmavbild 2026-05-21 kl  22 39 38" src="https://github.com/user-attachments/assets/3528c458-536b-42d7-b5e7-b3fea637f95b" />|<img width="435" height="327" alt="Skärmavbild 2026-05-21 kl  22 39 25" src="https://github.com/user-attachments/assets/33a4d03e-05eb-4ef5-9fb2-f13e7838a8a1" />|
|Heat treated 2 forward|<img width="440" height="324" alt="Skärmavbild 2026-05-21 kl  22 40 13" src="https://github.com/user-attachments/assets/297e62b5-1a15-4d1b-8f51-b692652ea6d3" />|<img width="429" height="330" alt="Skärmavbild 2026-05-21 kl  22 39 58" src="https://github.com/user-attachments/assets/1b3264f3-509a-4532-8803-43c6e7e9b44a" />|
|Heat treated 2 reverse|<img width="438" height="339" alt="Skärmavbild 2026-05-21 kl  22 41 01" src="https://github.com/user-attachments/assets/38b19e0d-71c6-4a77-86be-6c75e13c091b" />|<img width="437" height="326" alt="Skärmavbild 2026-05-21 kl  22 40 44" src="https://github.com/user-attachments/assets/8ab3528c-dfda-4207-9a36-bec21ff70ad7" />|
|Heat treated 3 forward|<img width="436" height="327" alt="Skärmavbild 2026-05-21 kl  22 41 34" src="https://github.com/user-attachments/assets/3ce4d31c-55bc-4809-ae8d-75f2207d9dc4" />|<img width="434" height="322" alt="Skärmavbild 2026-05-21 kl  22 41 24" src="https://github.com/user-attachments/assets/3610780d-b0c6-4f35-a54d-d9bd68c20738" />|
|Heat treated 3 reverse|<img width="451" height="329" alt="Skärmavbild 2026-05-21 kl  22 42 05" src="https://github.com/user-attachments/assets/3dc10b05-254f-4308-909f-596ac51f4484" />|<img width="439" height="338" alt="Skärmavbild 2026-05-21 kl  22 41 47" src="https://github.com/user-attachments/assets/fa2ee6c2-9052-43a0-a792-33af37f233f8" />|
|Control 1 forward|<img width="432" height="332" alt="Skärmavbild 2026-05-21 kl  22 43 18" src="https://github.com/user-attachments/assets/002bf5f3-01e8-4fdc-81ad-454867eab57c" />|<img width="438" height="325" alt="Skärmavbild 2026-05-21 kl  22 43 07" src="https://github.com/user-attachments/assets/01435be6-23cc-4d63-be64-4615c6017abd" />|
|Control 1 reverse|<img width="437" height="333" alt="Skärmavbild 2026-05-21 kl  22 43 30" src="https://github.com/user-attachments/assets/a1c31bbb-2727-4556-8255-90e8833e8ea9" />|<img width="445" height="334" alt="Skärmavbild 2026-05-21 kl  22 42 28" src="https://github.com/user-attachments/assets/a0ab2643-5ff2-4d71-9af7-df92da083a9d" />|
|Control 2 forward|<img width="430" height="322" alt="Skärmavbild 2026-05-21 kl  22 38 28" src="https://github.com/user-attachments/assets/c4425ff2-5941-4eb2-a616-f0c3251fea3b" />|<img width="431" height="325" alt="Skärmavbild 2026-05-21 kl  22 38 51" src="https://github.com/user-attachments/assets/00fa09b4-32b4-486b-bb23-4028050381ca" />|
|Control 2 reverse|<img width="430" height="331" alt="Skärmavbild 2026-05-21 kl  22 37 57" src="https://github.com/user-attachments/assets/0796507d-8f92-4dbb-aa7e-855c8bf21c45" />|<img width="439" height="328" alt="Skärmavbild 2026-05-21 kl  22 38 13" src="https://github.com/user-attachments/assets/f50a6c4e-080d-43f3-817b-451d65ea8217" />|
|Control 3 forward|<img width="433" height="330" alt="Skärmavbild 2026-05-21 kl  22 37 18" src="https://github.com/user-attachments/assets/711772b8-7702-4def-a913-59b235e6cf74" />|<img width="434" height="327" alt="Skärmavbild 2026-05-21 kl  22 37 44" src="https://github.com/user-attachments/assets/7bdba685-c667-44de-82e2-852e201bcf4a" />|
|Control 3 reverse|<img width="429" height="331" alt="Skärmavbild 2026-05-21 kl  22 36 41" src="https://github.com/user-attachments/assets/002f249f-4176-4c49-bf0c-0b061e23b8d8" />|<img width="432" height="325" alt="Skärmavbild 2026-05-21 kl  22 36 59" src="https://github.com/user-attachments/assets/5f5d61b7-bcc6-432b-a570-e2ec9320d4f6" />|

All raw samples contained approximately 22-23 million sequence with 51-52% GC content. Roughly half a million sequences were removed during trimming, and the post-trim GC content remained the same at 51-52%.

Furthermore, the report of all samples warned about the following both before and after trimming: 
- An imbalance in the nucleotide composition by more than 20%
- Presence of sequence duplications of more than 50%.

# 2 Assembling chromosome 3

The chromosome 3 genome was assembled using the Nanopore long read sequencing data, and the trimmed Illumina paired end forward and reverse sequencing data.

## 2.1 Long-read assembly

The Nanopore long read sequences were assembled using the software Flye. The flye.log output file reported a total assembly length of 16,823,629, consisting of 43 contigs, and with N50 = 2,073,827.

The software Bandage was used to visualise the assembly graph, which can be seen in Figure 1 below. As expected, the structure was mostly linear. There was also a larger loop and a few smaller loops and branches, which likely corresponds to repetitive regions that could not be fully resolved by Flye.

<img width="499" height="404" alt="Skärmavbild 2026-05-19 kl  10 23 52" src="https://github.com/user-attachments/assets/b59972d8-2c68-4a33-a051-2894259c5adb" />

_Figure 1: Visualized assembly graph using the software Bandage._


## 2.2 Polishing

### 2.2.1 Mapping short-reads

The trimmed paired-end short reads were mapped against the long read assembly using the software BWA-MEM2. The SAM output file was sorted and converted into .bam format with SAMtools, generating one output file containing alignments, and one BAM index file (.bai).

### 2.2.2 Polishing of assembly

The long read assembly was polished by using the software Pilon and the BWA alignment to identify and correct inconsistencies between the mapped Illumina short reads and the long read assembly.

According to the output file, the paired-end short-read fragments had a mean coverage of 302x across the assembly, and the mean total read depth across nucleotide positions was also 302x. This indicates strong support from the Illumina reads, increasing confidence in the polishing.

## 2.3 Assembly evaluation

### 2.3.1 Quality

The software Quast was used to evaluate the quality of the polished assembly of chromosome 3. 

The complete assembly was of length 16,906,993, consisting of 43 contigs, where the largest was 5,064,073 base pairs long. The value of N50 was 2,078,041, implying that all contigs longer than 2 million base pairs make up at least half of the assembled sequence. The value of L50 was 3, indicating that half of the assembly length was contained within three contigs. The GC content was 41.90%.
   
### 2.3.2 Completeness

The software BUSCO was used to asses the completeness of the genome assembly, evaluated based on evolutionary conserved genes. This assessment used the embryophyta_odb10 lineage to browse for conserved gene orthologs. 

According to the summary of the results displayed in Table 4 below, 152 conserved genes, out of the 1614 BUSCO groups, were found in the genome assembly. The majority was single copy, while six of them were duplicated. 90.1% of the genes in the BUSCO groups were not found in the assembly, which is to be expected due to the assembled genome consisting of one single chromosome out of 14 in total.

_Table 4: Summary of the results of the BUSCO evaluation, showing the completeness of the genome assembly._
|Metric|Value|percentage|
|----|----|----|
|Complete BUSCOs (C)|152|9.4%|
|Complete and single-copy BUSCOs (S) |146|9.0%|
|Complete and duplicated BUSCOs (D)|6|0.4%|
|Fragmented BUSCOs (F)|7|0.4%|
|Missing BUSCOs (M)| 1455 |90.1%|
|Total BUSCO groups searched | 1614 |100%|

# 3 Annotation preparation

## 3.1 Genome Masking

The softwares RepeatModeler and RepeatMasker were used to detect and mask repeats and low complexity regions by screening the polished assembly. The purpose of this is to avoid RNA seq mapping to these regions.

The first step was to, based on the genome assembly, create a database. The software RepeatModeler used this database while scanning the the assembly to detect the repeats and low complexity regions. To avoid unnecessary loss of data, these regions were softmasked by RepeatMasker, by replacing the sequences with their respective lowercase letters, leaving the non-masked assembly as uppercase.

The number of masked base pairs and their corresponding proportion of the genome assembly can be read in Table 5 below.

_Table 5: Summary statistics of the masked base pairs._
|Category|Length occupied (bp)|Percentage of sequence|
|---|---|---|
|Retroelements|1,209,307|7.15 %|
|LTR elements|1,209,307|7.15 %|
|DNA transposons|174215|1.03 %|
|Unclassified|2007548|11.87 %|
|Total interspersed repeats|3391070|20.06 %|

## 3.2 RNA mapping

The software Hisat2 was used to map all twelve RNA sequences to the polished and softmasked assembly. The output files containing alignments were converted to .bam format, and BAM index files were generated using SAMtools.

# 4 Annotation

The genome assembly of chromosome 3 was structurally and functionally annotated.

## 4.1 Structural annotation

The structural annotation was performed with the software Braker3, based on the mapped RNA-seq reads and the polished and masked genome assembly. The purpose of this is to predict gene models. A summary of the predicted genomic features is shown in Table 6 below.

_Table 6: Summary of genomic features predicted by Braker3._
|Feature|Count|
|---|---|
| gene | 1810 |
| transcript |1977|
| mRNA | 101 |
| exon | 9493 |
| CDS | 9493 |

## 4.2 Functional annotation

Functional annotation was performed using the software EggNOGmapper, which assigns COG functional categories, gene ontology (GO) terms, and protein descriptions to the predicted gene models.

Of 1429 proteins analysed, 1325 were functionally annotated. The number of proteins assigned to each COG category is displayed in Figure 2.

<img width="1337" height="451" alt="Rplot01" src="https://github.com/user-attachments/assets/158ef321-2670-41a2-865d-64f44e0f573f" />

_Figure 2: Bar plot displaying the number of proteins assigned to each COG category and their description._

# 5 Differential expression

Expression levels were quantified to enable differential expression analysis. Differential expression analysis were then performed to identify genes with significantly altered expression levels when exposed to heat stress.

## 5.1 Read counting

To quantify expression levels, the software featureCounts was used. By assigning read pairs from the RNA sequence sample to the annotated genes, it created a count matrix containing information such as gene identifier, length, and number of assigned read pairs for each of the RNA samples.

A summary report of the mapped to genes and the unassigned reads is given in Table 7. Approximately 1.4-1.6 million read pairs of each RNA seq sample were successfully assigned to annotated genes, and roughly 19-20 million read pairs were unassigned, which was expected since the RNA sequence data was mapped to a single chromosome instead of all 14.

_Table 7: Summary of assigned and unassigned read pairs._
|Control 1|Control 2|Control 3|Heat treated 1|Heat treated 2|Heat treated 3|
|---|---|---|---|---|---|
|Assigned|1584840|1,382,809|1,449,534|1,447,515|1,450,829|1,592,828|
|Unassigned_Unmapped|18,996,145|19,488,185|20,280,721|1,9691,479|19,130,958|19,552,217|
|Unassigned_Read_Type|0|0|0|0|	0|	0|
|Unassigned_Singleton|	0|	0|	0|	0|	0|	0|
|Unassigned_MappingQuality|	0|	0|	0|	0|	0|	0|
|Unassigned_Chimera|	0|	0|	0|	0|	0|	0|
|Unassigned_FragmentLength|	0|	0|	0|	0|	0|	0|
|Unassigned_Duplicate|	0|	0|	0|	0|	0|	0|
|Unassigned_MultiMapping|	457,604|	379,585|	406,263|	478,244|	405,147|	384,499|
|Unassigned_Secondary|	0|	0|	0|	0|	0|	0|
|Unassigned_NonSplit|	0|	0|	0|	0|	0|	0|
|Unassigned_NoFeatures|	362,997|	417,595|	394,584|	378,292|	316,982|	4,078,387
|Unassigned_Overlapping_Length|	0|	0|	0|	0|	0|	0|
|Unassigned_Ambiguity|	13,256|	15,399|	15,774|	10,603|	8,566|	12,214|

## 5.2 Expression analysis

The differential expression analysis was performed using the software DESeq2, which is an R package testing for differential expression.

Displayed below is the principal component analysis (PCA) plot (Figure 3), which shows that the expression pattern of control 1 differs to control 2 and 3, which are similar. All heat treated samples have a clear clustering.

<img width="800" height="600" alt="PCA_plot" src="https://github.com/user-attachments/assets/310c4402-5da1-489e-8070-469cfe93d2f4" />

_Figure 3: PCA plot of expression patterns the heat treated samples and the controls._

Upregulated and down regulated genes were determined by using log2 fold change, with threshold |Log2FoldChange| > 1, and significant genes were determined by using p-value < 0.05. 445 statistically significantly differentially expressed genes were found, of which 212 were up regulated and 233 were down regulated. Moving forward, only the 15 most significant genes will be analysed.

Shown below is the Volcano plot with the top 15 most significant genes marked (Figure 4). Labels are based on the annotation by EggNOGmapper, see table 8, and genes not annotated by EggNOGmapper are labeled with the gene ID given by featureCounts.

<img width="1620" height="902" alt="Rplot04" src="https://github.com/user-attachments/assets/fe2152f8-29d4-4e67-a114-aaea15c497ad" />

_Figure 4: Volcano plot displaying up and down regulated genes, with the top 15 most significant genes labeled. Labels are based on the description given by EggNOGmapper, see Table 8, or gene ID given by featureCounts._

An overview of the top 15 most significant genes with statistics, descriptions, and their corresponding labels in the Volcano plot, is given in Table 8.

_Table 8: Overview of the top 15 most significant genes with labels corresponding to the volcano plot._
|Label|Gene ID|Regulation|log2FoldChange|padj|e-value|Cog Category|Description|
|-|-|-|-|-|-|-|-|
|PA1|g1173| Downregulated|      -6.210716| 3.460524e-21|8.97e-42|O|Belongs to the peptidase A1 family|
|YGGT|   g1319 |  Upregulated |      3.700265| 1.801965e-20|6.98e-32|S|YGGT family|
|HRGP| g1403 |  Upregulated  |     4.301793| 2.169492e-20|1.92e-19|S|Hydroxyproline-rich glycoprotein family protein|
|NAT|   g674| Downregulated   |   -3.750058| 9.595000e-19|0.0|F|nucleobase-ascorbate transporter|
|IMP DUF92|   g170 |  Upregulated    |   5.456163| 1.783595e-18|2.77e-166|S|Integral membrane protein DUF92|
 |Vasohibin|    g69 |  Upregulated     |  2.357313| 5.414166e-15|2.43e-181|S|Vasohibin|
|g261|    g261 |  Unregulated      | 4.916664| 7.102100e-15|NA| NA | NA |
  |HSP70|  g764  | Upregulated |      4.407918| 1.001187e-13|0.0|O|Belongs to the heat shock protein 70 family|
 |g718|   g718   |Upregulated  |     4.432826| 2.970383e-13|NA| NA | NA |
 |NAM|  g1104| Downregulated   |   -2.727944| 3.440769e-13|3.14e-77|K|No apical meristem (NAM) protein|
 |CBP|    g51 |Downregulated    |  -2.504694| 5.536240e-13|7.59e-190|S|Calmodulin-binding protein|
 |HSP60|   g420 |  Upregulated     |  3.618969| 5.536240e-13|0.0|O|Belongs to the chaperonin (HSP60) family|
 |PK|  g1085  | Upregulated      | 2.168940| 2.808572e-12|0.0|G|Belongs to the pyruvate kinase family|
 |g1103|  g1103 |Downregulated   |   -3.978634| 5.414604e-12|NA| NA | NA |
  |g777|  g777 |  Upregulated    |   3.516437| 7.976520e-12|NA| NA | NA |

Four of the genes had no matches in the database used by EggNOGmapper. Two of the 15 most significant genes were annotated as up regulated heat shock proteins, HSP70 and HSP60 (Figure 4, Table 8). Although both of these genes received an e-value of 0.0, which is quite high and indicates weak evidence of the match not being random, the annotations (heat shock protein which was up regulated during heat stress exposure) seem reasonable.



