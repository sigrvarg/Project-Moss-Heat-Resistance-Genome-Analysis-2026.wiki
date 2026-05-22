The steps of preprocessing, analysis and evaluation in this project follows the project plan visualized under Workflow Chart in the Project Plan section. The softwares and their use are described in this section.

## Reads Preprocessing, DNA and RNA:
### 1. FastQC
The initial quality assessment was performed with FastQC, version 0.12.1-Java-17. FastQC is used for evaluation of reads for quality control. Analysis s performed on experimental raw reads and does not change the data. Analysis can identify for example adapter content, GC content and low quality bases which can negatively affect analysis. Identifying these elements provides knowledge about the data set and what quality of results can be expected from the final analysis.

### 2. Trimmomatic
Trimmomatic is a software used from trimming raw data. In this project, version 0.39-Java-17 was used. Trimming removes adapters and low-quality bases from DNA and RNA reads. In this project, Trimmomatic was applied to paired end reads with a sliding window. The following parameters were used: LEADING:3, TRAILING:3, SLIDINGWINDOW:4:15, MINLEN:36. These were chosen since they are the default parameters and they are neither too aggressive in trimming or too relaxed, providing a stable default trimming approach.
 
### 3. FastQC post trimming evaluation
Using the same version as previously, FastQC was performed again on the trimmed reads. This facilitated comparison of reads before and after trimming, showing the effects of trimming in the data. 

## Genome Assembly:
### 4. Genome assembly, Flye
Assembly of DNA long reads into contigs was performed to assemble the chromosome. The software Flye, version 2.9.6-GCC-13.3.0, was used for this. The software uses trimmed DNA long reads from Oxford Nanopore Technologies, ONT, producing assembled contigs and a graph showing a visual representation of the assembly.

### 5. Genome polishing, Pilon
Since long reads typically have a lower quality than short reads, it is common practice to enhance the assembly quality by using short reads. This is known to result in a higher quality assembly for downsream analysis. In this case, Illumina DNA short reads were used to polish the Flye assembly using the software Pilon, version 1.24-Java-17. The assembled genome in fasta format. The short reads were indexed and made into a .bam file using the software bwa, version 2.3-GCC-13.3.0, and samtools, version 1.22.1-GCC-13.3.0. 

### 6. Assembly masking, Repeat Masker
Eucaryotic genomes typically contain a lot or repeated sequences, which complicate analysis. These are masked before annotation, which ensures only exons are left unmasked. 

To perform masking, Repeatmodeler, version 2.0.7-foss-2024a, was used to build a moss reference database. Repeatmasker, version 4.2.1-foss-2024a, was then used to perform masking using the polished chromosome assembly and the moss database. With the flag -nolow, low complexity reads were ignored and with -xsmall the repeats were masked in lower case to aid downstream analysis. The software was made to output in gff format. 

### 7. RNA mapping, Hisat2
RNA reads were mapped to the polished genome to find which parts of the chromosome were transcribed into proteins. For this analysis, version 2.2.1-gompi-2024a of Hisat2 was used. A genome index was created and then used to run Hisat2 on the genome which resulted in a bam file. 

### 8. Structural Annotation, BRAKER3
BRAKER3 was used, softmasking, contigs longer than 5000 because of the quality scores after pilon/flye

### 9. Functional Annotation, eggNOGmapper

### 10. RNA read counting, featureCounter 

### 11. DE Analysis, DESeq2

## Assembly Evaluation:
### BUSCO

### QUAST
