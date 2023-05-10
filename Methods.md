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
Orthlogy between assembly and close relative | BLAST | Variable | 2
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

## 2. Preprocessing

Reads preprocessing of the genomic Illumina reads was performed with Trimmomatic. Since the reads have been preprocessed already, there was not much left to correct, but the step was still performed for learning purposes. The quality of the results of the preprocessing were later evaluated using FASTQC once again, but this time the quality had dropped. Therefore, we decided to continue the analysis using the non-processed data.

* What do the LEADING, TRAILING and SLIDINGWINDOW options do?

LEADING, TRAILING, and SLIDINGWINDOW are three common options in quality control software, which are used to identify and potentially remove low-quality bases from sequencing reads in FASTQ files. LEADING option identifies and removes low-quality bases from the beginning of the reads, TRAILING option performs the same function for the end of the reads, and SLIDINGWINDOW option removes low-quality bases within a specific window size moving across the read. These options are useful for improving the accuracy of downstream analyses such as genome assembly or variant calling.

## 3. Genome Assembly

To assemble the E. faecium genome, the first step involved using Canu to assemble the PacBio sequence data, without the need for separate preprocessing due to Canu's correction and trimming included features. The genome size of E. faecium was obtained from the original paper and used as an input for this step. Additionally, a separate assembly was generated later using Spades with Illumina and Nanopore data, as described in the "Extra Analyses" section.

The assembly that Canu produced from the PacBio reads had 13 contigs which is better than expected from the results of the paper. The authors have used Celera to assemble the genome which is related to Canu and generated an assembly with 15 contigs, a few of which were discarded due to low coverage.

* What information can you get from the plots and reports given by the assembler (if you get any)?

Canu assembly provides various plots and reports that can help in evaluating the quality of the assembly. The most informative of them are the assembly report which contains information on the assembly statistics, such as the number of contigs, the N50 value, and the total assembly length, as well as the coverage distribution plot, the assembly graph and the repeat analysis.

* What intermediate steps generate informative output about the assembly?

Canu has some intermediate steps including preprocessing and read correction. The output of these steps can provide information on the number of reads that were filtered out and the length distribution of the remaining reads as well as the quality of the reads and the corrections that were made.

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


