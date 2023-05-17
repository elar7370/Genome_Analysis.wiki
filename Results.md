## 1. Reads Quality Control

**Forward strand:**

<img src="https://github.com/elar7370/Genome_Analysis/assets/128775524/291d30dd-4d0d-41a2-b955-a675367226b2" width="600" height="500">

**Reverse strand:**

<img src="https://github.com/elar7370/Genome_Analysis/assets/128775524/d3458ce7-709c-4316-9f38-702dd363273d" width="600" height="500">

As we see in the pictures above, the quality of the Illumina DNA reads of both strands seems very good, so we could proceed the analysis using these ones. However, we have decided that we will preprocess them using Trimmomatic to ensure that the quality will be the optimum.

## 2. Preprocessing

**Forward strand:**

<img src="https://github.com/elar7370/Genome_Analysis/assets/128775524/a6a1aaf0-1b0a-496c-b657-ae1f01578ebf" width="600" height="500">

**Reverse strand:**

<img src="https://github.com/elar7370/Genome_Analysis/assets/128775524/2c4c5f21-27f2-4d4b-aabd-813140cd6ea3" width="600" height="500">

The quality of the reads after the trimming doesn't seem to be significantly different than the initial one. This was expected since our data are already pretrimmed. Therefore, we continue our analysis using the original data.

## 3-4. Genome Assembly - Assembly Evaluation

The Illumina DNA reads were assembled by Spades, while the Nanopore and PacBio DNA reads were assembled with Canu. For Canu, the preprocessing step was not performed manually, since Canu has some intermediate steps including preprocessing and read correction. The assemblies were later evaluated using Quast.

**Canu Assembly - Quast**

<img src="https://github.com/elar7370/Genome_Analysis/assets/128775524/21bd1c60-1781-43c5-af72-61cef871d13e" width="300" heigh="500">

The evaluation of Canu assembly resulted in the following statistics: the number of contigs is 13 and the longest contig has a length of 2.775.788 bp. The total length of the assembly is 3.171.207 bp and N50, NG50, N75 and NG75 have all lengths of 2.775.788 bp. The number of N's per 100 kbp is 0 and GC content is 37.75%. The above show us that the assembly is really good, because the biggest part of the reference is covered by one single contig (almost 90%).

**Canu Assembly - Mummerplot**

<img src="https://github.com/elar7370/Genome_Analysis/assets/128775524/e6b8abcd-920c-4f56-9b9a-0209406a6e8f" width="600" height="500">

Mummerplot was also created for Canu assembly indicating that the reference genome is completely covered by our assembly, while being in several different contigs. There are also a few sites indicative of translocations, but the general picture looks sufficient enough to continue with our analysis.

**Spades Assembly - Quast**

<img src="https://github.com/elar7370/Genome_Analysis/assets/128775524/4e4e7bce-a6fc-464c-956d-f03e787dc1be" width="300" height="500">

The evaluation of Spades assembly resulted in the following statistics: the number of contigs is 149 and the longest contig has a length of 711.410 bp. The total length of the assembly is 3.171.207 bp and N50 and NG50 have length of 485.854 bp, while N75 and NG75 have lengths of 200.255 bp and 245.308 bp respectively. The number of N's per 100 kbp is 0 and GC content is 37.64%. This assembly is also of high quality, but since Canu assembly resulted in less contigs with one of them covering the chromosome, the analysis will continue using Canu one.

## 5-6. Alignment - Assembly Correction

<img src="https://github.com/elar7370/Genome_Analysis/assets/128775524/490001a9-26e5-4abe-921f-55fa6cff2a57" width="400" height="400">

DNA Illumina reads were aligned to Canu assembly using BWA and the final assembly was corrected using Pilon. The final contigs are 13 with length shown in the picture above.

## 7. Annotation

For the annotation, Prokka was used which identified 3.092 protein-coding, 20 rRNA, 1 tmRNA and 85 tRNA sequences. The paper has identified 3.095 protein-coding sequences, which shows that our results are pretty close to the original ones, and therefore, our assembly is actually accurate. 

## 8. Synteny Comparison

<img src="https://github.com/elar7370/Genome_Analysis/assets/128775524/c49efd1c-e411-42d9-88cf-28b23eb9626c" width="600" height="400">

Although Synteny is usually carried out in different species to look at conservation of homologous genes and gene order, I did a synteny analysis using ACT to do a quality check between my assembly and the reference genome. This is an overall comparison of my assembled genome with that of the reference and we can see that there is a good overlap of genes that are found to be similar between the two, meaning that our assembly overall is of comparable quality to other assembled genomes. As seen on the comparison, there is one major inversion on the main chromosome. This is probably due to the different interpretation of origin between the assemblers because of the circularity of the genome.

## 9-10. RNA Mapping - Reads Counting

<img src="https://github.com/elar7370/Genome_Analysis/assets/128775524/a076d59a-f4c9-43cc-bf53-80705af628b5" width="600" height="500">

The RNA Illumina reads were mapped to the Pilon assembly, enabling us the counting of reads of specific genes in the two different environments using HTSeq. As we see in the histograms above, the profiles looks similar in both environments (BH and Human Serum), indicating that in both conditions, there are multiple genes that are lowly expressed and fewer ones that are highly expressed (more reads map back to them). This was expected, but the interesting part lies in the differential expression of the same genes in the two environments.

## 11. Differential Expression Analysis 

<img src="https://github.com/elar7370/Genome_Analysis/assets/128775524/606771ad-8495-4774-8570-742908661061" width="500" height="400">

**a) PlotMA showing the significant results only (2LogFoldChange <= -1 and 2LogFoldChange >= +1).**

<img src="https://github.com/elar7370/Genome_Analysis/assets/128775524/51f9a5d4-b2a2-43d0-b7df-86fd4280f02d" width="700" height="550">

**b) Gene expression levels in environment rich in nutrients (blue) and human serum (purple). Overall profiles look similar with some regions indicating higher expression levels in BH (peaks in the beginning of the sequence), while some other indicate higher expression levels in human serum (peaks in the middle-end of the sequence).**

<img src="https://github.com/elar7370/Genome_Analysis/assets/128775524/c977a1c3-f7b2-477d-8ee7-d87a00d6e06f" width="400" height="300">

**c) Summary of the significantly differentially expressed genes. The total number is 1191, with 604 upregulated and 587 downregulated ones.**

<img src="https://github.com/elar7370/Genome_Analysis/assets/128775524/5d989973-52f4-4403-b889-16a3b16426e8" width="600" height="500">

**d) Heatmap of the 20 most significantly differentially expressed genes in the two environments (2LogFoldChange <= -1 or 2LogFoldChange >= +1 and padj < 0.001). With red colour, upregulation is depicted, while with blue, downregulation of the expression of genes is visualised. As shown in the heatmap, there are several genes that their expression levels are downregulated in the human serum and more analysis will show which genes these are.**

Name | Protein | GO Biological Process | GO Molecular Function | GO Cellular Component | Function |
-------------- | ---------------------------------------- | :------: | :-----------: | :------: | :------------------------------:|
`JIANFGGN_00039` | Guanine/hypoxanthine permease PbuO | GO:0055085 | GO:0015205, GO:0022857 | GO:0016020 | Transmembrane transporter activity |
`JIANFGGN_00050` | Putative transcriptional regulatory protein | - | - | - | - |
`JIANFGGN_00051`| tRNA(Met) cytidine acetate ligase | - | - | - | - |
`JIANFGGN_00052` | 2-methoxy-6-polyprenyl-12C4-benzoquinol methylase2C mitochondrial | - | - | - | - |
`JIANFGGN_00053` | Ribosomal silencing factor RsfS | - | - | - | - |
`JIANFGGN_00054` | Hypothetical protein | - | - | - | - |
`JIANFGGN_00057` | Putative protein YqeH | - | - | - | - |
`JIANFGGN_00058` | Hypothetical protein | - | GO:0008962 | - | Phosphatidyl-glycero-phosphatase activity |
`JIANFGGN_00059` | Acetyl-coenzyme A carboxylase carboxyl transferase subunit alpha | GO:0006633 | GO:0016743, GO:0003989, GO:0016874 | GO:0009317 | Acetyl-CoA carboxylase and ligase activity |
`JIANFGGN_00060` | Acetyl-coenzyme A carboxylase carboxyl transferase subunit beta | GO:0006633 | GO:0003989 | GO:0009317 | Acetyl-CoA carboxylase activity |
`JIANFGGN_00061` | 2-oxoglutarate carboxylase small subunit | - | GO:0005524, GO:0046872, GO:0016874 | - | ATP-binding and ligase activity |
`JIANFGGN_00062` | 3-hydroxyacyl-[acyl-carrier-protein] dehydratase FabZ | GO:0006633 | GO:0016836 | - | Hydro-lyase activity |
`JIANFGGN_00063` | Biotin carboxyl carrier protein of acetyl-CoA carboxylase | GO:0006633 | GO:0003989 | GO:0009317 | Acetyl-CoA carboxylase activity |
`JIANFGGN_00064` | 3-oxoacyl-[acyl-carrier-protein] synthase 2 | GO:0006633 | GO:0016747, GO:0016746, GO:0004315 | - | Acyltransferase and 3-oxoacyl-synthase activity |
`JIANFGGN_00065` | 3-oxoacyl-[acyl-carrier-protein] reductase FabG | GO:0006633 | GO:0016491, GO:0051287, GO:0004316 | - | Oxidoreductase and NAD binding activity |
`JIANFGGN_00066` | Malonyl CoA-acyl carrier protein transacylase | - | GO:0004314, GO:0016740 | - | S-malonyltransferase activity |
`JIANFGGN_00067` | Acyl carrier protein | GO:0006633 | - | - | - |
`JIANFGGN_00068` | 3-oxoacyl-[acyl-carrier-protein] synthase 3 | GO:0006633 | GO:0016746, GO:0004315 | - | Acyltransferase and 3-oxoacyl-synthase activity |
`JIANFGGN_00069` | Hypothetical protein | GO:0006355 | GO:0003700 | - | DNA-binding transcription factor activity |
`JIANFGGN_00078`| Hypothetical protein | - | - | - | - |


In the above table, the expression of the first two genes is upregulated, while the expression of the rest is downregulated in the human serum. The upregulated ones, are expected since Guanine/hypoxanthine permease for example, utilises alternative sources of nucleotides to sustain DNA and RNA synthesis and does not depend on the restricted amount of essential nucleotides and purines of the human serum. As for the downregulated ones, Acetyl-CoA related proteins and Fab proteins are involved in many biochemical pathways that require a lot of resources in order to be maintained. This poses problems in a nutrient limited environment like the human serum, therefore the downregulation of the expression of such genes, conserves resources and helps in the energy maintenance. 
Worth noticing here is that some proteins identified as "hypothetical" during our annotation step, were found to have gene ontology terms and a predicted function. For example, `JIANFGGN_00058` has a phosphatidyl-glycerol-phosphatase activity and `JIANFGGN_00069` has a DNA-binding transcription factor activity. These genes might be worth of more extensive research. 


## 12. Plasmid identification

<img src="https://github.com/elar7370/Genome_Analysis/assets/128775524/2f7e5ebd-e05b-4e55-b251-1962403ad1cc" width="600" height="500">

Since Spades was not able to identify any plasmid sequence in our assembly, PlasmidFinder was used. As seen above, six sequences from our assembly were identified belonging to different plasmids: rep1, rep2, rep14, rep17, rep29 and repUS15.  

## 13. Antibiotic resistance potential

<img src="https://github.com/elar7370/Genome_Analysis/assets/128775524/6d45b56d-3e36-4304-8197-85dd495dfa9e" width="600" height="650">

Above is the list of Antibiotic resistant potential genes identified in ResFinder based on our assembly. Among the genes are the VanHAX and msrC resistant genes identified by the paper's researchers. The genes give resistance to antibiotics like vancomycin, teicoplanin, trimethoprim, erythromycin, telithromycin, quinupristin, pristinamycin, virginiamycin, tobramycin, dibekacin, gentamicin, sisomicin, and netilmicin. 