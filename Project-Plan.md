## Introduction
_Niphotrichum japonicum_ is a very stress-tolerant bryophyte, capable of surviving prolonged heat and drought conditions. It is therefore a great system to analyze and study to gain insights into what genetic makeup that causes this kind of resilience. This understanding may later be put to use in agriculture, creating crops that are more resilient to extreme environmental conditions. A _de novo_ chromosome-level genome assembly of _Niphotrichum japonicum_, by Zhou et al. (2023), revealed both conserved and species-specific mechanisms that connects to the underlying heat-stress response of the plant. This was done by using short and long reads (Illumina and Nanopore) and genome-wide chromatin interactions (Hi-C) of the moss, as well as the sequenced transcriptome (Illumina) under heat stress conditions during different time spans. 

### Aim
The aim of this project is to do a similar study as Zhou et al., i.e. construct a genome assembly on chromosome-level to study what genetic basis of _Niphotrichum japonicum_ makes it stress tolerant, especially in regards to heat resilience. It is also a project that serves as a practical teaching moment, where I will learn more about bioinformatic methods and tools useful when analysing sequence data.

The _primary question_ to uncover during this project is: Which genes and what types of gene expressions result into _Niphotrichum japonicums_ high heat stress tolerance?

_Further analyses_ will include a gene enrichment analysis to find unique genes and/or differentially expressed genes (DEGs) in _Niphotrichum japonicum_, as well as additional assembly evaluation with Merqury. Questions related to these analyses are the following: 
* Which biological processes are significantly enriched among the genes that are differentially expressed under heat stress in _Niphotrichum japonicum_?
* Does the k-mer-based quality and completeness of the polished _Niphotrichum japonicum_ differ from the metrics obtained from BUSCO and QUAST? If so; how?

## Workflow 
This project will follow a complete genome-analysis pipeline, kicking of with pre-processing of raw sequencing reads and finishing of with differential expression analysis. The table below depicts the overview of the pipeline. First, raw Illumina short reads will be quality checked using FastQC, followed by trimming with Trimmomatic, where low-quality bases and adapters are removed. After the trimming, FastQC is once again used to ensure that the data is of high quality and ready for usage. The Nanopore long reads will then be assembled into a draft genome using either Flye or canu, after which the assembly will be polished using Illumina short reads and the software Pilon, this to correct base-level errors. Both BUSCO and QUAST will then be used to evaluate the assembly. Once the assembly is validated, structural and functional annotation will be predicted and assigned using BRAKER3 for gene prediction and eggNOG-mapper for functional annotation. Before that the RNA-seq reads will be mapped to the polished genome using hisat2. The final step is the differential expression analysis, where the mapped RNA-seq reads to the genome is quantified with featureCounts, and analyzed with DESeq2 to identify genes that are expressed differently under heat stress conditions. 

_**Table 1.**_ Overview of Project Pipeline
| Analysis step | Process | Software |Time for run|
| ---- | ---- | ---- | ---- |
|**Pre-processing**|Trimming of low-quality bases/adapters and quality check (before and after trim)|FastQC and Trimmomatic|~10 min and ~1 hr per file (1 core)|
|**Genome assembly**|Genome assembly using Nanopore long reads|Flye|~3 hr|
|**Polishing**|Correction of errors and assembly improvement using Illumina short reads|BWA, Pilon & RepeatMasker|~1 hr & ~24 hr|
|**Quality assessment**|Evaluation and assessment of genome assembly and quality metrics|BUSCO and QUAST| < 15 min (1 core)|
|**Annotation**|Prediction of gene structures and assignment of biologically functional roles|hisat2, BRAKER3 and eggNOG-mapping|~24 hr for RNA-mapping, ~8 hr for BRAKER3 (2 core) and ~18 hr (2 core)|
|**Expression analysis**|Identify genes which change expression due to certain heat stress|featureCounts and DESeq2| ~12 h and few minutes for DESeq2|

### Additional analyses workflow
The additinal analyses will be incorporated in the workflow as following: 
* Gene enrichment analysis: I will extract GO terms from the functional annotation and thereafter define gene sets (i.e. unique genes and/or DEGs). After this I will use an R enrichment tool, such as rrvgo, identify enriched GO categories and then relate them back to heat-stress biology.
* Assembly evaluation with Merqury: I will generate a k-mer database from Illumina short reads, run Merqury on the polished assembly, and then finally evaluate the genome quality using k-mer-based completeness and QV scores. This will be used in addition to the results from BUSCO and QUAST.  


## Data management
The majority of the project will be run on UPPMAX, where my home directory has a 32 Gb storage limit. I will therefore minitor this limit, and several actions will be taken to ensure not going over it. Symbolic links (`ln -s`) will be used to to access raw data, instead of copying these. Additionally, large files will be stored in compressed format whenever it works. 

My project directory will also be divided into seperate folders: `/analyses`, `/code`, `/data`. Where each folder will have numerical prefixes, for organization. Documentation and code scripts will be stored on the github repository. As for metadata, this will be stored in a systemic matter, e.g. a .csv file. 

## Timeframe
The project is run over roughly a two-month period and there are a few time bottlenecks to take into account, therefore it is important to always stay on top of the analysis and follow the time-line as provided below. There are mandatory analysis checkpoints during the project where certain analysis steps must be completed, these are also highlighted in the table as compuslory sessions where the steps mentioned above must be completed prior to the session. 


_**Table 2.**_ Timeline of the Project
|Date|Hours|Process|Done|
|--|--|--|--|
|27/3|2|**Seminar (compulsory)**|✅|
|08/4|4|**GitHub workshop (compulsory)**|✅|
|10/4|4|Project Plan|✅|
|15/4|4|Genome assembly|✅|
|16/4|4|**Genome assembly (compulsory)**|✅|
|21/4|4|Genome polishing|✅|
|24/4|4|Genome masking|✅|
|28/4|4|**Annotation (compulsory)**|✅|
|5/5|4|Annotation|✅|
|8/5|4|Buffer - maybe get a head start on RNA mapping|✅|
|11/5|4|**RNA mapping (compulsory)**|✅|
|13/5|4|Read counting|✅|
|19/5|4|**DE analysis (compulsory)**|
|22/5|4|Wiki - oversee that everything is in it|
|26/5|7|Project presentation|


