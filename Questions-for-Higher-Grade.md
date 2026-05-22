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

(Copied from the wiki page for Genome Assembly)
Several intermediate steps in Flye generate informative output. Draft contigs are generated in the `00-assembly` stage. In the `10-consensus` stage, reads are aligned back to the draft contigs to compute a consensus sequence and provide error-correction statistics. This step can be viewed as Flye's internal read-correction stage, improving base-level accuracy before repeat resolution. The `20-repeat `step outputs the repeat graph, revealing unresolved repeats and structural ambiguities. In `30-contigger`, Flye generates the final contigs and contig-level statistics. Then finally, the `40-polishing` step internally polish the assembly and improve accuracy, as well as provide coverage information. All this output is of great importance when evaluating coverage, repeat complexity, contiguity, and also sequence accuracy throughout the assembly process.

9. How many contigs do you expect? How many do you obtain?

Ideally I'd expect 1 large contig, but instead got 43. This could for example be due to unresolved or repetetive regions. 

10. Do you expect the same result between different assemblers, for the same data? If you tried different assemblers, what differences do you see in the result and why do you think that is?

Trying different assemblers would not produce identical results on the same dataset, as they all use different algorithms and handle errors and repeats differently. Contig number, N50, and error profiles can therefore vary between tools. 

11. What are the k-mers? What are the problems and benefits of choosing a small or a large k-mer?'

K-mers are specific sub-sequences with length k, that originate from e.g., DNA or RNA. Small k-mers are usually more sensitive but can cause unnecessary noise in analysis due to usual random appearances. Larger k-mers resolve repeats better and are more unique, but require more computational resources as well as higher coverage.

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

The overall alignment rate ranged from 8.4% to 9.4%, for all biological replicates. In this instance, the RNA-seq libraries used for mapping represent the transcriptome for the whole moss genome, while the reference assembly contains only chromosome 3. The "low" alignment rate, reads mapping back to contigs, can therefore be explained by the fact that most transcripts must originite from other chromosomes, and thus only a small fraction of reads align to chromosome 3.

20. What do you interpret from your read coverage differences across the genome?

If I had assembled the entire genome this would probably be more easy to answer, because then we could see how the RNA-seq mapped only to the genes that are expressed during heat-treatment. Now the read coverage is skewed largely due to me assembling only chromosome 3. 

21. Do you see big differences between replicates?

No, they were roughly the same. All the replicate alignment rates ranged from 8.4% to 9.4%. 

### Read counting
22. What is the distribution of the counts per gene (plot a histogram of read counts per gene)? Are most genes expressed? How many counts would indicate that a gene is expressed?

<img width="750" height="450" alt="featurecounts" src="https://github.com/user-attachments/assets/bcacd952-65a2-4a25-9122-48ce4deb7792" />

(Taken from wiki page about read counting)
The first histogram (total read counts per gene, for all genes) show a very skewed distribution, with a large number of genes with zero counts. This means that most annotated genes are not being expressed under the sampled conditions. In the second histogram zero-count genes were removed and the distribution of expressed genes instantly become more smooth. We can see that many genes have low to moderate counts, with quite many genes found with an increasing count and then how there is a more rapid decline, and only a small number have very high counts. As can be seen, most genes are not expressed, as we have a big spike at the zero count mark. For the genes that are expressed, counts over 10 are usually set as the minimal counts threshold for distinguishable expression, as genes with fewer than 10 reads generally are considered weakly expressed with the risk of not providing reliable statistical signals. Genes above the set threshold (total counts > 10) are viewed as more reliable and used for downstream analysis. 

### Expression analyses
23. If your expression results differ from those in the published article, why could it be?

Differences between my expression results and those found in the published article, by Zhou et al., could be due to several reasons. First and foremost, the analysis made by Zhou et al. covered the entire genome, meanwhile my analysis only included chromosome 3. Even though I found differentially expressed genes, resulted by heat-treatment, the amount of genes overall are reduced in comparison. Other important expression patterns related to heat-resistence may very well be found on other chromosomes for N. japonicum, and therefore not covered during my analysis. In addition, the conditions of heat-treatment were the same but the article had samples from multiple time points instead of only one, enabling the authors to see dynamic changes found in the gene expressions

24. How do the different samples and replicates cluster together?
<img width="350" height="550" alt="heatmap" src="https://github.com/user-attachments/assets/62ec96eb-cb05-4d9a-802f-2fc30bc32e18" />
<img width="350" height="550" alt="heatmap" src="https://github.com/user-attachments/assets/8f410a1f-a8d5-4b36-9823-d09d0b9c4f77" />

The heatmap in show clear separation between control and heat-treated samples, following the same pattern as the PCA plot. Biological replicates can also be seen clustered tightly together within each condition.

25. How did you sort your differential expression results? Why?

I sorted my DE analysis results based primarily on adjusted p-values as these reduce the amounts of false positives, elements of error exisitng in the p-value. 

26. Do you need a normalization step? What would you normalize against? Does DESeq do it?

DESeq2 performs a normalization step automatically, using a median-of-ratios method, which normalize each gene's counts againts a pseudo-reference sample which the software obtaines from the geometric mean across all samples. This step is needed to account for differences in sequencing depth and library composition between samples. 

27. What would you do to increase the statistical power of your expression analysis?

In order to improve statistical power I would perhaps add more biological replicates, add samples from other time points, and obviously the big one; expand the analysis beyond one single chromosome, preferably the entire genome.

## Further analyses

### Assembly Evaluation with Merqury
1. What is a k-mer and why is it useful in assembling genomes?

A k-mer is a sub-sequence with length k, originating from a longer sequence such as DNA or RNA. K-mers are useful when assembling genomes as they "simplify" massive sequence data into more manageable and overlapping puzzle pieces. They can help detect overlaps, correct errors, and also resolve repeats without aligning whole reads. They can also be useful in evaluating assemblies (as with Merqury). 

2. What does your k-mer distribution look like? Is it different from your expectations?

<img width="550" height="550" alt="merqury_chr3 pilon_chr3 spectra-cn fl" src="https://github.com/user-attachments/assets/d78e4c0b-c1c3-43ea-97b5-f39afa1d2342" />

_**Figure 1**_. Spectra-cn plot generated from Merqury. The plot shows how many times unique k-mers, from the trimmed Illumina reads, appear within the polished assembly. The x-axis represents k-mer multiplicity, the amount of times a specific k-mer appears across the Illumina reads. The y-axis on the other hand shows the count of the unique and different k-mer sequences that share the same coverage level. 

My k-mer distribution was roughly what I expected, especially after I understood what my spectra plots showed, and related it back to coverage. My main peak, red-filled curve, from the spectra-cn plot showed k-mers that were captured exactly once (i.e., single copy) in the assembly, and the peak relates to the k-mers sequencing depth (~310x) which was very similar to the mean coverage obtained after polishing with Pilon (303x). This is also very expected as the Illumina reads, serving as the "ground truth" in Merqury, also was used in the polishing. So in the polishing step with Pilon, Illumina reads helped correct remaining errors, such as small indels or local misassemblies. When evaluating the polished assembly with Merqury, only Illumina reads were used for this and that explains again why the main peak on the spectra-cn plot centers around this range as well. 

The only difference, or small confusion, would be the "grey shoulder" in the plot that reaches down from the y-axis until 200 k-mer multiplicity. This region represent k-mers that exist in the Illumina reads but did not appear in the final assembly. The draft assembly generated by Flye had a mean coverage of 578x, and could have viewed Nanopore sequences with lower sequencing depth as contamination or noise, and discarded those bits do for the final assembly. The Illumina reads still containing those dropped sequences, could be the ones popping up in the read-only "grey shoulder" on the plot.  

3. Why does Merqury use raw reads and not the assembly as “ground truth”?

Because the Illumina raw reads are of higher accuracy and contain lower base-level accuracy. They represent the true genome sequences better compared to longer reads (Nanopore) which are prone to higher error-rates. 

4. Why is choosing k important?

Choosing k-mer is critical for Mercury. The k-mers must be unique enough to the represent the assembly yet short enought to also to be well supported by the Illumina reads. Too small k-mers makes them less unique and too large k-mers will not be supported enough (appear many times in the Illumina reads). Both of the cases will affect QV scores, completeness and spectra plots. It's therefore important to find just the right k-mer that is suitable for the assembly as well as Illumina reads. 


### Gene enrichment analysis for unique and/or DEGs using GO terms
1. Choose one significantly enriched GO term and identify the genes from your dataset that contributed to its enrichment. If you want, you could try to visualise it with treemapPlot()
2.  Find one GO term with many annotated genes that wasn’t significantly enriched. Explain why.
3. Which GO term had the lowest adjusted p-value? How does it compare to the non-adjusted p-value? How would you explain the change?