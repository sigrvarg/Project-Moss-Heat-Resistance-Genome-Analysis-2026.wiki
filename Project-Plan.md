# Project Plan Genome Analysis of Heat Resistance of Moss

## Introduction
To organize and plan the work of this project, the following project plan details the aim, main analyses, softwares and timeline that structures this project. The main objectives listed below are all part of the analysis which will result in an assembled and annotated chromosome 3, which is used to identify genes which are differentially expressed in the moss due to heat stressors. The data is organized according to the chart on the page Data Structure in the wiki.  

The workflow and timeline below identify some bottle necks and possibilities for parallell analysis. The main bottle neck is assembly with Flye, which will be time consuming and is a requirement for further analysis. One possibilitiy for parallell analysis are to run RNA trimming and quality control at any time before the quality control of the genome is complete, for example while Flye assembly is running. Another possibility is to do functional annotation in parallell with read counting and DE analysis. 

## Objectives
The aim of the project is to produce the following main findings:
* Genome assembly of chromosome 3
* Structural and functional gene annotation
* Differential expression analysis and comparison

## Software
Reads preprocessing is performed using FastQC and Trimmomatic on the short reads. Genome assembly is performed on the long nanopore reads using Flye, and errors are corrected using short read Illumina sequences with Pilon. The quality of the assembly is the performed using QUAST and BUSCO. Before annotation, the assembly repeat regions are masked using RepeatMasker. The genome is the structurally annotated using BRAKER3 and then functionally annotated with eggNOGmapper. In order to identify differentially expressed genes, RNA sequences are mapped using STAR and analysed using the R package DeSeq2. Visualization can then be performed with IGV since it compares short reads to long reads and also genomic annotation. An extra analysis in the form of HiC scaffolding can also be performed. Damtools or Picard is used to filter out secondary alignments and mark optical duplicates and Yahs is used for scaffolding.
    
## Workflow Chart
<img width="1920" height="380" alt="Assembly (5)" src="https://github.com/user-attachments/assets/eb05d262-0c82-4f01-9bbc-fd2b9bfde0f4" />

## Time plan - Soft Deadlines
With the assumption that a little more time than stated in the instructions might be needed and that if the instructions states that it takes 5 hours with 4 cores, it should take 10 hours with 2 cores, which is the core limit for the project.

| Date | Task | Software | Estimated Time |
| --- | --- | --- | --- |
| 10/4 | Project Plan | Github | - |
| 14/4 | Quality Control DNA | FastQC | 20 minutes for 2 runs|
| 14/4 | Trimming DNA| Trimmomatic | 50 minutes per file (1 core)|
| 16/4 | DNA Assembly | Flye | 40h (2 cores) |
| 21/4 | Polishing | Pilon | 12h (2 cores) |
| 22/4 | Assembly Evaluation | QUAST | 15 minutes (1 core)|
| 22/4 | Assembly Evaluation| BUSCO | - |
| 23/4 | Quality Control DNA | FastQC | 20 minutes for 2 runs|
| 23/4 | Trimming DNA| Trimmomatic | 50 minutes per file (1 core)|
| 24/4 | Genome Masking | RepeatMasker | 3,5h (2 cores)|
| 5/5 | Structural Annotation | BRAKER3 | 35h (2 cores) |
| 6/5 | Functional Annotation | eggNOGmapper | 2h (1 core) |
| 11/5 | Mapping | STAR | 15 minutes (8 cores)|
| 13/5| Read Counter | featureCount | 12h (1 core)|
| 19/5 | Differential Gene Expression, DE | DESeq2 | 1h |
| 19/5 | HiC Scaffolding | Yahs | 2h (2 cores)|
| 22/5 | Wiki | Github | 8h |
| 26/5 | Project Presentation | - | - |