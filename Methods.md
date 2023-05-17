## **Hardware**

The tools used here were accessed through computer clusters through Uppsala University Rackham, the computations were performed on resources provided by SNIC through Uppsala Multidisciplinary Center for Advanced Computational Science.

Software was pre-installed on the cluster therefore there may resource heavy dependencies that could impact the choice of tools for individual re-analysis. All software was run by first loading the module that contained all software used here, then loading the necessary software within batch scripts.

## **Software**

Analysis tools used by Zhang et al.:

> Assembly:

> * Celera (for long reads)
> * SPAdes(long and short reads)

> Alignment:

> * bwa(-M)

> Annotation

> * Prokka

> Synteny/Phylogeny analysis

> * MEGA
> * ParSNP



Analysis | Software | Time | Cores
-- | -- | -- | --
Reads Quality Check | FastQC | 10 minutes | 2
Trimming raw reads | Trimmomatic | 2 hours | 2
Contig & Scaffold Assembly | Spades | 2 hours | 2
Contig Assembly | Canu | 4 hours | 2
Genome Assembly quality check | Quast | 5 minutes | 2
Read-assembly alignment | BWA | 1 hour | 2
Assembly Correction | Pilon | 1 hour | 2
Annotation of corrected assembly | Prokka | 5 min | 2
Orthlogy between assembly and reference | BLAST | Variable | 2
Synteny | ACT/Artemis | Variable | NA
Differential read counts | HTseq | 4 hours | 2
Differential Expression Analysis | DESeq | Variable | NA

<!--EndFragment-->



## 1. Reads Quality Control

The Illumina raw sequence data underwent quality control using FastQC, which is a fast and easy program that provides basic statistics on per base sequence quality, GC-content and N-content, per sequence GC-content, sequence length distribution, sequence duplication levels, overrepresented sequences and Kmer-content. Both genomic Illumina read files passed the quality checks with very good results and did not exhibit any low quality issues. As per the FastQC results, there is no need to preprocess the data, although trimming will still be performed for learning purposes, and the untrimmed reads will be utilized in future analyses. There are no expected issues related to the quality of the reads.

* What is the structure of a FASTQ file?

A FASTQ file is a file format that holds the original sequencing data in a specific structure. Each read within this file format is made up of four lines, the first starting with an '@' symbol and containing a sequence identifier, followed by the second line that holds the DNA sequence itself, then the third line starting with a '+' symbol that can hold optional information related to quality or a sequence identifier, and finally the fourth line holds the quality scores for the bases found in the second line.

* How is the quality of the data stored in the FASTQ files? How are paired reads
identified?

FASTQ files contain sequencing data quality scores, which indicate the probability of base calling errors during the sequencing process. Each quality score is represented in the FASTQ format using an ASCII character that corresponds to a numerical value on the Phred scale. Software used to generate FASTQ files converts the numerical values to ASCII characters for storage in the file.

Paired reads in FASTQ files are identified using sequence identifiers that are present in the first line of each read. In paired-end sequencing, two reads are generated from each DNA fragment and identified as pairs based on their sequence identifiers, which are nearly identical except for one digit that distinguishes the first from the second read. This information is used to accurately match and analyze paired reads for improved sequence assembly or analysis.

* How is the quality of your data? What can generate the issues you observe in your data? Can these cause any problems during subsequent analyses?

Both genomic Illumina read files passed the quality checks with very good results and did not exhibit any low quality issues. As per the FastQC results, there is no need to preprocess the data, although trimming will still be performed for learning purposes, and the untrimmed reads will be utilized in future analyses. There are no expected issues related to the quality of the reads.

## 2. Preprocessing

Reads preprocessing of the genomic Illumina reads was performed with Trimmomatic. Since the reads have been preprocessed already, there was not much left to correct, but the step was still performed for learning purposes. 

* How many reads have been discarded after trimming? How can this affect your future analyses and results?

There were none of the reads discarded after trimming, probably because the quality of the reads was pretty high since they were already preprocessed. 

* How is the quality of your data after trimming?

The quality of the results of the preprocessing were later evaluated using FASTQC once again, but this time the quality had dropped. Therefore, we decided to continue the analysis using the non-processed data.

* What do the LEADING, TRAILING and SLIDINGWINDOW options do?

LEADING, TRAILING, and SLIDINGWINDOW are three common options in quality control software, which are used to identify and potentially remove low-quality bases from sequencing reads in FASTQ files. LEADING option identifies and removes low-quality bases from the beginning of the reads, TRAILING option performs the same function for the end of the reads, and SLIDINGWINDOW option removes low-quality bases within a specific window size moving across the read. These options are useful for improving the accuracy of downstream analyses such as genome assembly or variant calling.

## 3. Genome Assembly

To assemble the E. faecium genome, the first step involved using Canu to assemble the PacBio sequence data, without the need for separate preprocessing due to Canu's correction and trimming included features. The genome size of E. faecium was obtained from the original paper and used as an input for this step. Additionally, a separate assembly was generated later using Spades with Illumina and Nanopore data, as described in the "Extra Analyses" section.

* What information can you get from the plots and reports given by the assembler (if you get any)?

Canu assembly provides various plots and reports that can help in evaluating the quality of the assembly. The most informative of them are the assembly report which contains information on the assembly statistics, such as the number of contigs, the N50 value, and the total assembly length, as well as the coverage distribution plot, the assembly graph and the repeat analysis.

* What intermediate steps generate informative output about the assembly?

Canu has some intermediate steps including preprocessing and read correction. The output of these steps can provide information on the number of reads that were filtered out and the length distribution of the remaining reads as well as the quality of the reads and the corrections that were made.

* How many contigs do you expect? How many do you obtain?

The assembly that Canu produced from the PacBio reads had 13 contigs which is better than expected from the results of the paper. The authors have used Celera to assemble the genome which is related to Canu and generated an assembly with 15 contigs, a few of which were discarded due to low coverage.

* What is the difference between a ‘contig’ and a ‘unitig’?

A contig is a sequence of DNA that is derived from the assembly of overlapping reads, while a unitig is a contiguous sequence of DNA that is derived from the assembly of reads without gaps or interruptions. The difference between them lies in the fact that a contig may contain gaps or interruptions due to incomplete coverage, sequencing errors, or other factors, while a unitig represents a complete and uninterrupted sequence. Unitigs are therefore considered to be more accurate and complete than contigs, but they may be more difficult to assemble because they require more coverage and higher quality reads.

* What is the difference between a ‘contig’ and a ‘scaffold’?

A contig is a contiguous stretch of DNA sequence assembled from overlapping reads that do not have any gaps. A scaffold, on the other hand, is a set of contigs that are oriented and ordered based on additional information such as paired-end reads or physical maps, with gaps filled by inserting sequences such as mate-pair reads or long reads. A scaffold can span longer genomic regions than a single contig and provides a more accurate representation of the genome's structure.

* What are the k-mers? What k-mer(s) should you use? What are the problems and benefits of choosing a small kmer? And a big k-mer?

K-mers are substrings of length k that are extracted from the DNA sequences generated by high-throughput sequencing technologies. Choosing an appropriate k-mer size is crucial for de novo genome assembly because it affects the accuracy and contiguity of the resulting assembly.
Using a small k-mer size can increase the sensitivity to detect small variants and improve accuracy, especially in repetitive regions of the genome. However, small k-mers can also increase the number of erroneous k-mers, leading to increased computational complexity and decreased assembly contiguity.
On the other hand, using a large k-mer size can reduce the number of erroneous k-mers, leading to improved computational efficiency and higher assembly contiguity. However, large k-mers may not be able to resolve complex regions of the genome and may result in fragmented assemblies.
The choice of an appropriate k-mer size depends on the specific characteristics of the genome being assembled and the goals of the analysis. Generally, a k-mer size is recommended to not be larger than 80 % of the read length.

* Some assemblers can include a read-correction step before doing the assembly. What is this step doing?

Canu, a genome assembler designed for long-read sequencing technologies, includes a read-correction step before the assembly process. This correction step aims to remove errors in the reads caused by the high error rates inherent in long-read sequencing technologies. Canu uses a technique called "correction through overlap consensus" (COLOCO) to identify and correct errors in the reads based on overlapping regions with other reads. In this process, Canu first identifies overlaps between reads and then builds a "consensus sequence" for each overlapping region. The consensus sequence is then compared to the original reads, and any differences are corrected. This correction step helps to improve the accuracy and quality of the resulting assembly.

* How different do different assemblers perform for the same data?

Different assemblers can perform differently on the same dataset due to variations in their algorithms and approaches. While some assemblers may excel in certain areas, such as handling long reads or correcting errors, they may not perform as well in other areas. Additionally, assemblers may have different default parameters and settings that can affect the quality of the assembly.
Factors such as the size and complexity of the genome, the type and quality of the sequencing data, and the goals of the assembly can also influence the performance of different assemblers. Therefore, it is important to carefully evaluate and compare the results of different assemblers for a specific dataset and task, rather than relying solely on the performance of a single assembler.

* Can you see any other letter apart from AGTC in your assembly? If so, what are those?

There are no other letters in the assembly. If there were any, it would possibly be a result of sequencing errors, contamination, or other factors. For example, N is often used to represent an unknown nucleotide or a gap in the assembly, while other letters like R, Y, W, and K may indicate ambiguity in the base call due to sequencing errors or incomplete coverage.

## 4. Assembly Evaluation

Assembly evaluation was carried out with Quast and resulted in the following statistics: the number of contigs is 13 and the longest contig has a length of 2.775.788 bp. The total length of the assembly is 3.171.207 bp and N50, NG50, N75 and NG75 have all lengths of 2.775.788 bp. The number of N's per 100 kbp is 0 and GC content is 37.75%. The above show us that the assembly is really good, because the biggest part of the reference is covered by one single contig (almost 90%). Shorter reads could also be disregarded here.

Assembly was also evaluated using MUMmerplot (mummer algorithm) showing four long stretches (two of forward and two of reverse matches) both the Canu assembly and the reference assembly which is a good sign of quality. However, there are signs of small insertions and disagreements suggesting translocations. All in all, this comparison does look good though since the biggest and most important contigs match well.

* What do measures like N50, N90, etc. mean? How can they help you evaluate the
quality of your assembly? Which measure is the best to summarize the quality of
the assembly (N50, number of ORFs, completeness, total size, longest contig ...)

N50 and N90 are metrics used to evaluate the quality of an assembly. N50 represents the length of the shortest contig (or scaffold) that covers 50% of the total assembly length, while N90 represents the length of the shortest contig that covers 90% of the assembly length. 
Summary statistics such as N50 and N90 are helpful in assessing the quality of the assembly and making comparisons with other related assemblies or references. These measures can also be used to determine whether the assembly outcome meets the expectations.
Some measures are more informative than others, such as NG50 being preferred over N50 as it considers the genome size. However, it is recommended to evaluate all measures for a comprehensive assessment of the assembly. In this particular case, the longest contig may be the most informative and suitable for summarizing the assembly.

*  How does your assembly compare with the reference assembly? What can have
caused the differences?

The reference assembly has a total length of 2.919.198 bp, the number of N's per 100 kbp is 0 here as well and the GC content is 37.88%. 
While there are differences between the two assemblies, they are not significant enough to be alarming. They could have resulted from a variety of factors such as different raw data, assembly parameters, or polishing methods. 

* Why do you think your assembly is better/worse than the public one?

Canu was unable to assemble some sequences, without this being a big issue. Overall, the assembly produced during this project falls short of the quality of the reference assembly, but not with huge differences.

## 5. Alignment

Read mapping of the Illumina paired end reads over the Canu Assembly of long reads was performed with BWA and SAMtools. First, the assembly was indexed, then the reads were mapped to it with BWA and sorted with SAMtools. The results of the mapping step were used to polish and annotate the assembly (see 6 Assembly Correction, 7 Annotation).

* What is the structure of a SAM file, and how does it relate to a BAM file?

A BAM (Binary Alignment/Map) file is a binary representation of aligned sequencing reads in genomics. It consists of a header section and an alignment section. The header contains metadata such as reference genome information, sample identifiers, and alignment software details. The alignment section stores individual read alignments, each represented by a set of data fields including read sequence, mapping quality, genomic coordinates, and alignment flags. The BAM file structure allows for efficient storage and retrieval of aligned sequencing data, facilitating downstream analysis tasks like variant calling and gene expression quantification.

* What is the structure of vcf and bcf files?

A VCF (Variant Call Format) file is a standard file format used to store genomic variations, such as single nucleotide polymorphisms (SNPs) and small insertions/deletions (indels). It consists of a header section and a data section. The header contains metadata describing the file, reference genome information, and sample descriptions. The data section stores variant information for each genomic position, including the genomic coordinates, reference allele, alternate allele(s), quality scores, and genotype information for multiple samples if available.
A BCF (Binary Variant Call Format) file is a compressed and indexed binary version of the VCF file. It has a similar structure to VCF but is more efficient for storage and retrieval. BCF files store variant information in a binary format, allowing for faster access and reduced file size compared to VCF.

## 6. Assembly Correction

The assembly correction was performed using Pilon, over the alignment of Illumina reads to Canu Assembly. During the genome assembly process, errors such as base substitutions, insertions, and deletions can occur due to various factors such as sequencing errors, repetitive sequences, and misassemblies. Pilon addresses these errors by using information from high-quality sequencing reads (short Illumina reads) to correct errors in the assembly.

## 7. Annotation

Annotation was performed on the assembly of PacBio reads with the Canu assembler after the correction/polishing step with the Illumina reads. In other words, the Pilon output (more complete one of all) was used for the annotation. Prokka, a tool for both structural and functional annotation of prokaryotic genomes, was used to perform this step.

* What types of features are detected by the software? Which ones are more reliable a priori?

Prokka utilizes a prediction algorithm to identify various types of genetic sequences, such as protein-coding, tRNA, rRNA, signal leader peptides and non-coding RNA. The reliability of rRNA prediction is high due to their high conservation and easy detection, as well as the prediction of tRNA genes is made with confidence because of the structural information available for them.

* How many features of each kind are detected in your contigs? Do you detect the
same number of features as the authors? How do they differ?

The algorithm resulted in the annotation of 3092 protein-coding genes, 20 rRNAs, 85 tRNAs and 1 tmRNA. The published paper suggests 3095 coding sequences. The two numbers differ but are fairly similar to each other, exactly as expected.

* Why is it more difficult to do the functional annotation in eukaryotic genomes?

Functional annotation of eukaryotic genomes is more challenging due to their larger and more complex nature, including the presence of repetitive sequences, alternative splicing, and gene fusion events. Additionally, eukaryotic genomes may have a higher proportion of non-coding regions, which makes identifying protein-coding genes more difficult. The lack of comprehensive functional databases and the presence of gene families with multiple paralogs further complicates the annotation process.

* How many genes are annotated as ‘hypothetical protein’? Why is that so? How
would you tackle that problem?

There are 1338 genes marked as hypothetical proteins. Hypothetical proteins can be classified into two categories, "hypothetical" and "conserved hypothetical," based on whether or not there are known homologs for them. Finding the function of such proteins can be challenging, but various methods such as comparative genomics, protein-protein interaction studies, clustering, and genome context analysis can be used to investigate their function. These methods involve analyzing fusion events, gene conservation, and co-occurrence across different species.

* How can you evaluate the quality of the obtained functional annotation?

To assess the accuracy of an annotation, there are various methods that can be employed. One approach is to ensure that the annotations are consistent with what is known about the species, that no important genes are missing, and that there are no strange genes included that are irrelevant. Additionally, it is recommended to compare the annotation to a curated annotation from a related reference genome and verify if there are any significant discrepancies.

* How comparable are the results obtained from two different structural annotation
softwares?

The comparability of results between two structural annotation software programs can vary depending on various factors, such as the complexity of the genome and the methods used by each software. Therefore, it is important to carefully evaluate the output of each software and compare it to known information from curated annotations or experimental data. In theory, they should be comparable.

## 8. Synteny Comparison

In order to compare synteny, BLASTn was used. The samples compared were the reference genome (found in NCBI) and the Pilon output fasta file (corrected assembly after polishing step with short reads). The resulting alignment was then visualised in ACT/Artemis software.
Synteny between two genomes exists when there are regions of genome sequence or a certain number of genes that are co-arranged together with the other genome. Synteny is usually interrupted because of rearrangments in the genome, like insertions, translocations or inversions. Analysing synteny is useful to depict mutations and construct phylogenies.

* How relevant is the output format that you choose?

When using BLASTn, it is quite important to specify the output format since this will determine the results one gets. In our case, the output also needs to be readable by ACT for the visualisation, so we choose -outfmt 6.

* How do the resulting hits vary when you change the minimum e-value?

Changing the minimum e-value is a way of filtering the quality of the hits that will be returned as results.

* How is the alignment score calculated?

The BLASTn alignment score is calculated by assigning score for each aligned pair and then summing up the scores for the whole alignment. For identical letters the score is +2 and for non-identical it is -3. Gap openings are penalized stronger than gap extensions.

* How important is the number of threads when you blast against a database, or
against a particular sequence?

Choosing a higher number of threads when blasting against a database is important since it can take a lot more time, while blasting against only one sequence is rather quick.

## 9. RNA Mapping

Read mapping of the Illumina RNA paired end reads over the Canu Assembly of long reads was performed with BWA and SAMtools same way as it was performed for DNA reads (reads were mapped to the assembly with BWA, sorted and indexed with SAMtools). The results of the mapping step were used to count the reads (see 10 Reads Counting) and perform differential expression analysis (see 11 Differential Expression). 

* What percentage of your reads map back to your contigs? Why do you think that
is?

Most of the reads from BH serum, around 98.80% map back to the the contigs, while reads from Serum map back at a percentage of 98.55%. Reasons why not all the reads map back could be that the assembly is incomplete or sligthly flawed.

*  What potential issues can cause mRNA reads not to map properly to genes in the
chromosome? Do you expect this to differ between prokaryotic and eukaryotic
projects?

Issues that can cause mRNA reads to not map properly to genes include an incorrect reference genome, poor sequence quality, alternative splicing, post-transcriptional modifications, and non-coding RNA. These issues can affect both prokaryotic and eukaryotic projects, but eukaryotic projects may be more complex due to additional factors such as introns and non-coding RNA.

* What percentage of reads map to genes?

Around 50% of both Serum and BH Serum reads map to genes. 

* How many reads do not map to genes? What does that mean? How does that
relate to the type of sequencing data you are mapping?

The above percentage was calculated after performing the HTseq algorithm, in which there was a flag used only for protein coding sequences. Therefore, many of the reads that didn't map to genes could be rRNA, tRNA or mtRNA for example. 

* What do you interpret from your read coverage differences across the genome?

* Do you see big differences between replicates?

There are currently no major differences in the mapping of the three biological replicates.

## 10. Reads Counting

Mapped RNA reads were counted with the Python package HTSeq that uses the BAM file generated in the previous step as well as the gff file produced during annotation. 

* What is the distribution of the counts per gene? Are most genes expressed? How
many counts would indicate that a gene is expressed?

The histogram that represents the number of reads per gene reveals that the majority of genes have no read counts, indicating that they are not expressed (looking like a Poison distribution). According to the definition of gene expression, a gene is considered expressed only if the read count is greater than zero, which means there is at least one transcript present.

## 11. Expression Analysis

Differential expression analysis of the RNA sequence data retrieved from cultures grown in BH and serum was performed with the R package DESeq2.

* If your expression results differ from those in the published article, why could it be?

In the paper, they found that the most significantly diffentially expressed genes are 991, including ones responsible for the translation of the Phosphoribosylformylglycinamidine synthase 2, and Acyl carrier protein etc. The expression results that we obtained differ in the sense of the number of differentially expressed genes (1191 in total), even though the parameters-thresholds were defined in the same way (2LogFoldChange <=-1 or >=1 and padj < 0.001). This can be a result in differences in the Reads Counting process or even the assembly itself. While the number might differ, the genes themselves seem to be similar, as Acyl carrier protein for example, was also obtained as a highly differentially expressed gene along with many others related to Acetyl-CoA and Fab proteins.

* How do the different samples and replicates cluster together?

The PCA performed on the rlog-transformed data shows that the samples cluster together according to the different growth conditions that were applied and almost all of the variance is actually explained by these different conditions (BH and Human Serum).

* What effect and implications has the p-value selection in the expression results?

The selection of the p-value threshold in expression analysis has significant effects and implications. The chosen threshold determines the trade-off between false positives and false negatives. A stringent threshold reduces the risk of false positives but may result in missing true differentially expressed genes (false negatives). A lenient threshold increases the likelihood of false positives but may capture more true positives. Therefore, the p-value selection directly affects the reliability, sensitivity, and interpretability of the results, influencing the identification of biologically meaningful gene expression changes.

* What is the q-value and how does it differ from the p-value? Which one should you use to determine if the result is statistically significant?

The p-value evaluates the significance of a single test result, indicating how likely it is to have occurred by chance. It helps determine if there is evidence against the null hypothesis. On the other hand, the q-value estimates the proportion of false discoveries among rejected hypotheses when conducting multiple tests simultaneously. It provides a way to control the expected false discovery rate. While the p-value focuses on individual tests, the q-value addresses the challenges of multiple testing by accounting for the increased likelihood of false positives.

* Do you need a normalization step? What would you normalize against? Does DESeq do it?

Normalization is crucial for differential expression analysis to remove technical biases. DESeq incorporates normalization by calculating scaling factors based on gene-wise ratios. This ensures valid comparisons by addressing sequencing depth and library size variations. By applying normalization, DESeq enhances the accuracy of downstream analysis, enabling reliable and meaningful results.

* What would you do to increase the statistical power of your expression analysis?

To increase the statistical power of the analysis, several ways can be followed. For example, setting appropriate significance thresholds to minimize false positives and increase the confidence in the identified differentially expressed genes. Another way is by independent filtering which involves removing weakly expressed genes from the analysis before applying multiple testing adjustments. This way, you can focus on more confidently expressed genes and prioritize those that are more likely to represent true biological differences.

## 12. Plasmid identification

To identify plasmids in the assembly, Spades (Illumina and Nanopore reads) was used with the flag `--plasmid` which produced a result indicating presence of zero plasmids. Therefore, PlasmidFinder was used (using Pilon corrected assembly) on the web browser (https://cge.food.dtu.dk/services/PlasmidFinder-2.0/) which managed to identify the plasmids. 

## 13. Antibiotic Resistance Potential

To identify genes with antibiotic resistance potential, ResFinder was used (using Pilon corrected assembly) on the web browser (https://cge.food.dtu.dk/services/ResFinder/) which gave similar results to the ones obtained in the original paper. 