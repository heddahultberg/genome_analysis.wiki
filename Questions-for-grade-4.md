Here are the questions and answers for grade 4, most of the answers are already answered in the different pages related to the steps but I will add them in here as well for clarity. 

### Reads quality control
1. How is the quality of your data?
The quality of the data differed a bit depending on the type of reads. For the Illumina reads the quality was very high, the same goes for the RNA-seq, meanwhile the Nanopore reads was flagged as poor quality (by FastQC). But this was also expected as Nanopore reads are more prone to error, have higher error rate, and FastQC is developed for short reads. 

2. What can generate the “fails” in FastQC that you observe in your data? Can these cause any problems during subsequent analyses?
Taken from page about pre-processing
Fails in the QC (for Nanopore reads) could be observed in metrics such as per base sequence quality, per sequence quality scores and sequence duplication levels. These FastQC "fails" are mainly caused by the inherently higher error rate of Nanopore sequencing and also by the fact that FastQC is optimized for short-read data, such as Illumina, which makes long-read datasets (Nanopore reads) appear worse than they actually are. 


### Reads preprocessing
3. How many reads have been discarded after trimming?
6,777 reads had been discareded after trimming, accounting for 0.03% of the total reads. 

4. How can this affect your future analyses and results?
The proportion of dropped reads was very minimal and should therefore not have meaningful/harmful effects on the downstream analyses. 

5. How is the quality of your data after trimming?
The quality after trimming improved a bit, even though the quality prior to trimming was high. 

6. What quality threshold did you choose for the leading/trailing/slidingwindow parameters, and why?
* ILLUMINACLIP (TruSeq3 adapters) - to remove any remaining adapter sequences
* LEADING:3 and TRAILING:3 - to remove low-quality bases at read ends
* SLIDINGWINDOW:4:15 - to trim regions where average quality dropped below Q15
* MINLEN:36 - to discard very short reads
These thresholds were chosen because the inital FastQC results only showed minor quality drops at the read ends, so by gently trimming (LEADING:3, TRAILING:3, SLIDINGWINDOW:4:15) I removed only the necessary low-quality tails, without over-trimming high-quality data.

### Genome and Metagenome Assembly
7. What information can you get from the plots and reports given by the assembler (if you get any)?
Among several things I obtained assembly statistics such as total length, number of contigs, N50 and mean coverage. I also used the software Bandage to view the assembly graph (assembly_graph.gfa) to see how well the contigs were connected, if there was any repetitive regions and so on. 

8. What intermediate steps generate informative output about the assembly?
Copied from the wiki page for Genome Assembly
Several intermediate steps in Flye generate informative output. Draft contigs are generated in the `00-assembly` stage. In the `10-consensus` stage, reads are aligned back to the draft contigs to compute a consensus sequence and provide error-correction statistics. This step can be viewed as Flye's internal read-correction stage, improving base-level accuracy before repeat resolution. The `20-repeat `step outputs the repeat graph, revealing unresolved repeats and structural ambiguities. In `30-contigger`, Flye generates the final contigs and contig-level statistics. Then finally, the `40-polishing` step internally polish the assembly and improve accuracy, as well as provide coverage information. All this output is of great importance when evaluating coverage, repeat complexity, contiguity, and also sequence accuracy throughout the assembly process.

9. How many contigs do you expect? How many do you obtain?
Ideally I'd expect 1 large contig, but instead got 43. This could for example be due to unresolved or repetetive regions. 

10. Do you expect the same result between different assemblers, for the same data? If you tried different assemblers, what differences do you see in the result and why do you think that is?
Trying different assemblers would not produce identical results on the same dataset, as they all use different algorithms and handle errors and repeats differently. Contig number, N50, and error profiles can therefore vary between tools. 

11. What are the k-mers? What are the problems and benefits of choosing a small or a large k-mer?'
K-mers are specific substrings of length k within a longer sequence (e.g., DNA or RNA). Small k-mers are usually more sensitive (con) but can merge repeats (pro), while larger k-mers resolve repeats better (pro) but require cleaner reads as well as higher coverage (con).

12. Some assemblers can include a read-correction step before doing the assembly. What is this step doing?
This step identify and corrects sequencing errors. For example, Flye has a consensus step that aligns reads back to the draft contigs to compute a consensus sequence and provide error-correction statistics. Base-level accuracy is improved in this step. 

### Assembly evaluation
13. How does your assembly compare with the reference assembly? What could have caused the differences?
The table below shows results from QUAST, where the reference 
|Metric|Flye|Pilon|
|--|--|--|
|Contigs|43|43|
|Largest contig|5,054,216 bp|5,064,370 bp|
|Total length|16,823,629 bp|16,855,795 bp|
|GC (%)|42.06| 41.89|
|N50|2,073,827 bp|2,078,031 bp|

14. Do you think your assembly is better/worse than the public one?
It is very hard to tell, as I only assembled chromosome 3 and the public on is the whole-genome assembled. 

### Annotation
15. What types of features are detected by the software? Would you trust the prediction of some features over others and why?
BRAKER3 predicts several structural features, such as genes, transcripts, and exons. The predictions supported by strong RNA-seq evidence (e.g., exon-intron boundaries with clear splice junctions) are usually more reliable than features obtained from ab initio modelling, which could be less accurate for lowly expressed genes.  

16. How can you evaluate the quality of the obtained functional annotation?
The quality of the functional annotation can be evaluated by how many predicted genes/transcripts recieve informative assignments such as GO terms, functional descriptions, or KEGG pathways. Predicted transcripts that are supported by multiple independent annotations can often be seen as more reliable or accurate.

17. How many features of each kind are detected in your contigs? Do you detect the same number of features as the authors? How do they differ?
**_Table 1._** Summary statistics from BRAKER3
|Feature|Count|
|--|--|
|Genes|3146|
|Transcripts|3819|
|Exons|25,051|
|CDS|25,051|
|Introns|21,242|

These results clearly differ from the results of the article assembly, as once again I only assembled one chromosome and they assembled the entire genome. 

18. How many genes are annotated as ‘hypothetical protein’? Why is that so? How would you tackle that problem?
Add how many genes that were labeled hypothetical! Roughly around a 1000. 
Functional descriptions provide a more interpretable and direct result of what the predicted genes function as. In this instance we obtained quite a low number of genes which was assigned functional descriptions (compared to the total transcripts that were annotated). This could be due to various underlying causes, such as our moss having species-specific genes which makes it impossible for eggNOG to assign functional description, if no characterized ortholog exists. Niphotrichum japonicum is a non-model organism and therefore lacks a fully curated genome database and probably also have a limited representation in orthology databases. eggNOG may find a distant ortholog but no functional annotation that follows it. To address this issue one could perhaps use additional annotation tools such as InterProScan, which would search for isolated functional motifs or domains


### Mapping
19. What percentage of your reads map back to your contigs? Why do you think that is?
20. What do you interpret from your read coverage differences across the genome?
21. Do you see big differences between replicates?
Read counting
22. What is the distribution of the counts per gene (plot a histogram of read counts per gene)? Are most genes expressed? How many counts would indicate that a gene is expressed?

### Expression analyses
23. If your expression results differ from those in the published article, why could it be?
24. How do the different samples and replicates cluster together?
25. How did you sort your differential expression results? Why?
26. Do you need a normalization step? What would you normalize against? Does DESeq do it?
27. What would you do to increase the statistical power of your expression analysis?