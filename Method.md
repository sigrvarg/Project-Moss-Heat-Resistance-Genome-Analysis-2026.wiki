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
Struktural annotation is performed to identify locations of different element in the genome, which can later be assigned function. BRAKER3 was used for this annotation on the previously masked genome and the 6 RNA mapped bam files. BRAKER3 was run with the flags softmasking, which marks any non protein coding sequences in lower case letters, and the flag min_contig which ensures only contigs longer than 5000 bases are used. The contig size filter was used because of the contig quality scores after assembly, where contigs shorter than this value had lower coverage. 

### 9. Functional Annotation, eggNOGmapper
After genome element locations were found in the previous step, each element was assigned a function using eggNOGmapper, version 2.1.13-gfbf-2024a. This step identifies which parts of the genome are protein coding, which is used to identify what the differentially expressed gene functions are. The flag go_evidence directed that only experimental evidence should be used for annotation, since enxperimental data has stronger evidential backing. The flag itype was used to specify that proteins was the input data and the gtf from BRAKER3 was used. The data base used was rackham and the database mode, specified with flag m, was diamond.

### 10. RNA read counting, featureCounter 
To determine differential expression, the number or reads per protein coding exon sequence needs to be found. To count the reads, featureCounter version 2.1.1-GCC-13.3.0 was used. The default setting of counting exon reads was used, together with the flag p for paired read input files. With flag countreadpairs since this means reads are counted in paris instead of individually, which ensures reads are not double counted and therefore gives a true representation of how many reads are in the data. 

### 11. DE Analysis, DESeq2
DeSeq2 was used to perform differential expression analysis in R. Counts lower than 10 were filtered out since they were not deemed significant and the data was normalized to improve analysis. The results were used to generate several plots showing visualizations of the expression of different samples and for different genes across samples. 
 
## Assembly Evaluation:
### BUSCO
BUSCO was run by using the pilon polished genome as input and with the flag l specifying the dataset viridiplantae_odb10, same as used in the article. BUSCO provides statistical output on assembly statistics such as N50 value, number of contigs and total contig lenght, as well as complete BUSCO's,  complete single copy BUSCO's and complete duplicated BUSCO's. 

### QUAST
QUAST provides similar analytical results to BUSCO and was run using only the polished genome. It provides plots of contig cumulative lenght, CG content and Nx plot and a report file containing information such as contig length, GC content and N50 values. 