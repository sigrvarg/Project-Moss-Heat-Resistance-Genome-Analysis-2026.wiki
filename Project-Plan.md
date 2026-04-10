# Project plan Genome analysis of heat resistance of moss

## Introduction
To organize and plan the work of this project, the following project plan details the aim, main analyses, softwares and timeline that structures this project. The main objectives listed below are all part of the analysis which will result in an assembled and annotated chromosome 3, which is used to identify genes which are differentially expressed in the moss due to heat stressors. The data is organized according to the chart on the page Data Structre in the wiki.  

## Objectives
The aim of the project is to produce the following main findings:
* Genome assembly of chromosome 3
* Structural and functional gene annotation
* Differential expression analysis and comparison

can do trimomatic and short reads simultaneously for ex(??)
trim only short reads(??)

## Software

Reads preprocessing is performed using FastQC and Trimmomatic on the short reads. 


Genome assembly is performed on the long nanopore reads using Flye, and errors are corrected using short read Illumina sequences with Pilon.  

The quality of the assembly is the performed using QUAST and BUSCO. (is it possible to do this simultaneously with masking?)

Before annotation, the assembly repeat regions are masked using RepeatMasker.

The genome is the structurally annotated using BRAKER3 and then functionally annotated with eggNOGmapper.

In order to identify differentially expressed genes, RNA sequences are mapped using BWA/STAR and analysed using the R package DeSeq2

Visualization can then be performed with IGV since it compares short reads to long reads and also genomic annotation. (??)

An extra analysis in the form of HiC scaffolding can also be performed. Damtools or Picard is used to filter out secondary alignments and mark optical duplicates andYahs is used for scaffolding.
    
## Workflow Chart
![alt](https://github.com/sigrvarg/Project-Moss-Heat-Resistance-Genome-Analysis-2026/blob/main/Assembly%20(1).png)
## Soft Deadlines
With the assumption that a little more time than stated in the instructions might be needed and that if the instructions states that it takes 5 hours with 4 cores, it should take 10 hours with 2 cores, which is the core limit for the project.

| Date | Task | Software | Estimated Time |
| --- | --- | --- | --- |
| 10/4 | Project Plan | Github | - |
| 14/4 | Quality Control | FastQC | 20 minutes for 2 runs|
| 14/4 | Trimming | Trimmomatic | 50 minutes per file (1 core)|
| 14/4 | Preprocessing RNA | - | - |  (is the RNA preprocessing?)
| 16/4 | DNA Assembly | Flye | 40h (2 cores) |
| 21/4 | Polishing | Pilon | 12h (2 cores) |
| 22/4 | Assembly Evaluation | QUAST | 15 minutes (1 core)|
| 22/4 | Assembly Evaluation| BUSCO | - |
| 24/4 | Genome Masking | RepeatMasker | 3,5h (2 cores)|
| 5/5 | Structural Annotation | BRAKER3 | 35h (2 cores) |
| 6/5 | Functional Annotation | eggNOGmapper | 2h (1 core) |
| 11/5 | Mapping | BWA/STAR | 1h (2 cores) / 1h (2 cores)|
| 13/5| Read Counter | featureCount | 12h (1 core)|
| 19/5 | Differential Gene Expression, DE | DESeq2 | a few minutes |
| 19/5 | HiC Scaffolding | Yahs | 2h (2 cores)|
| 26/5 | Project Presentation | - | - |