# Genome Analysis
## Project Plan
### Background

The following project is based on the study performed and described in the paper:

"RNA-seq and Tn-seq reveal fitness determinants of vancomycin-resistant Enterococcus faecium during growth in human serum” (2017) by Xinglin Zhang et al. 

Enterococcus faecium is a bacterium commonly found in the human digestive system, but it can cause bloodstream infections in hospitalized patients. Certain strains of the bacterium have become resistant to the most commonly used antibiotics, making these infections difficult to treat. Surviving and thriving in the human bloodstream, which lacks optimal nutrients, is challenging, and this study aims to identify the mechanisms that allow E. faecium to do so. Initially, the study investigates whether and how gene expression differs in human serum and nutrient-rich growth media. This is done by examining the transcriptomes (RNA-seq) of E. faecium grown in both environments. Subsequently, genes that promote the bacterium's growth in human serum are identified by comparing transposon sequencing data (Tn-seq) of transposon mutant libraries from both serum and plain growth medium.

**1. What is the aim of the project? What question are they trying to answer?**

This study aims to explore potential drug or treatment targets that can decrease the fitness of E. faecium. This is done by investigating how E. faecium is able to thrive in low-nutrient environments such as human serum and which genes are important for its growth.

Therefore, the questions that this research aims to answer are:

1. Which genes contribute to the growth of E. faecium in human serum?
2. What genes may serve as targets for the development of novel anti-infectives for the treatment of E. faecium bloodstream infections?

### Methods

**2. What type of analyses will you perform in order to answer these questions? And in which order? Which softwares will you use? Are there any time bottlenecks? If so, can you identify any analyses that will require longer times?**

The different analyses that will be performed to answer the above questions are described below roughly in the order they will be executed:

**Read Quality Control:**
Before starting the project, it is important to verify the adequacy of the sequencing data quality to proceed with the analysis and anticipate potential issues in later stages. With Illumina data, this will be performed before and after preprocessing, with **FastQC** which is a user-friendly software for quality control and will provide an overview of the data. PacBio reads will later be assembled with Canu which also includes a quality control step. (finished on 13/04/2023)

**Preprocessing:**
The data we'll use has already been partially prepared but may need further adjustments. To do this, we'll use **Trimmomatic** for Illumina sequences which can eliminate unnecessary data and trim adapter sequences. When assembling PacBio sequences, Canu will also handle trimming. (finished on 13/04/2023)

**Genome Assembly:**
To begin with, **Canu** will be used to assemble the PacBio sequencing data as it is designed for long read assembly. However, the paper reports that there was a gap in the resulting genome assembly which couldn't be resolved. Therefore, the second step will involve assembling the Illumina and MinION reads using **Spades**, which is able to handle multiple types of reads simultaneously. Genome assembly is a time-consuming process, taking several hours, so it is important to plan and execute both steps carefully in this project. (finished on 14/04/2023)

**Assembly Evaluation:**
After the genome assembly, it is important to assess its quality. This will be done using a software called **Quast**, which evaluates the overall quality of the assembly. Additionally, the two assemblies will be compared using a tool called **MUMmerplot**, which creates a visualization of the alignment of the whole genome. (finished by 18/04/2023)

**Annotation:**
**Prokka** will be used for annotation. It is a software tool for the fast structural and functional annotation of prokaryotic genomes. (finished by 19/04/2023)

**Synteny Comparison:**
**ACT** will be used for visualiuation and synteny comparison with a closely related genome. In order to perform synteny comparison of our assembled genome against a against close relative, the closest relative will be selected based on the phylogeny done by the Zhang et. al and the fna(fasta) file was collected from NCBI. The resulting file can then been visualized in Artemis/ACT. (finished by 20/04/2023)

**Alignment:**
**BWA** will be used to align paired-end RNA-seq as well as single-end Tn-seq reads to the assembled genome (align Illumina reads to PacBio assembly). (finished by 21/04/2023)

**Assembly Correction:**
The assembly will be then corrected using **Pilon**. (finished by 21/04/2023)

**Variant calling and Assembly quality:**
To calculate general assembly and alignement statistics, **BCFtools** was used for variant calling, coverage analysis and other quality measurements. In addition, the same software can identify variable sites in the genome like SNPs and small insertions and deletions. (finished by 25/04/2023)

**Differential Expression Analysis:**
Counting the mapped RNA reads for differential expression analysis will be done with **Htseq**, a Python package developed for exactly this purpose. This is a step that can take up to seven hours for the paired-end reads which will have to be considered. **DESeq2** will be used for statistical analysis of the output. (finished by 27/04/2023)

**Unmapped reads:**
From the alignment between Illumina and PacBio reads, the ones that were not mapped will be extracted using **Samtools**. They will later be assembled using **Spades** again. This step is to identify any existing plasmids. (finished by 28/04/2023)

**3. What is the time frame for your project? Can you define some time checkpoints for when you should have finished certain analyses? When do you need to have finished running all the softwares so you can start to analyze the data?**

The official checkpoints for the project are as follows: Genome assembly and annotation should be finished by April 14th, Comparative genomic analyses by May 2nd and RNA mapping by May 10th with the final presentations on May 17. Since the time frame for this project is around 7 weeks, the time spent for the software analyses will be roughly the first five weeks leaving the last two for evaluation of results.

**4. What types of data will you be handling? How much space do you need in order to store the data? (You might not know that in advance, but pay attention to this as you work and manage your available space!)**

The Data comes from the NCBI Sequence Read Archive (SRA), a repository of next-generation sequencing data. More specifically, the genomic data are **Pacific Biosciences RS II SMRT** long-reads, **Oxford Nanopore Technologies MinION with R7 flowcell chemistry** long-reads, and **Illumina HiSeq 100 bp pair-end** short-reads. Transcriptome data is available from 100 bp paired-end sequencing with the **Illumina HiSeq 2500** platform and Tn-seq data from 50 nt single-end sequencing with **Illumina HiSeq 2500**.
To avoid exceeding space allocation, some of the read files were pre-trimmed or subsampled. The files are named according to their SRA accession, which can also be found in the paper.

**5. How will you organize your data? (see “Project Organization”)**

To keep track of the data and results, it is important to properly organize the working directory. The proposed structure will be followed, and adjustments will be made if necessary. This involves creating separate directories for analyses, code, and data. The analyses directory will have folders for each step and method, and files will be organized numerically. The code directory will also be sorted numerically by method. The data directory will contain folders for metadata, raw data, and trimmed data.

