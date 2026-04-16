Data types which will be handled?
FastQC files are made up of short raw reads in .fastq and .fastq.gz format. Trimmomatic uses paired and unpaired sequencing reads in .fastq.gz format. Long DNA reads are used for genome assembly with Flye, FastQC files are used to store the reads. For polishing the assembly, Pilon uses the aligment and a .bam file to create a FASTA file output. To analyse the assembly, the FASTA file is used to produce assemblies, reports in txt or html format conserved single-copy orthologs and DNA sequences. To mask the repeat regions, repetitive DNA such as transposons are masked in the FASTA file.    Scaffolding uses mapped HiC reads and contigs in FASTA format. To annotate the structure, the exon/intron structure is used in combination with transcripts. For functional annotation, the identified proteins are found in databases such as KEGG, using eggNOGmapper. To identify differential expression, the RNA reads are counted using transcript abundance to create a count matrix which can be used in DESeq2 to make a table over the statistics and expression level for the genes. 

Performing these analyses requires some amount of storage. For this project, the available memory is 32 GB. The original article uses 120.08 Gb Illumina short reads, 79.16 Gb Nanopore long reads, and 116.88 Gb Hi-C data and their final genome assembly is 191,608,406 bp long. For this project, only long reads, short reads and Hi-C for chromosome 3 were used. These reads were also samples so that not all reads were used, lowering the amount of raw data.In the article it can be deduced that chromosome 3 is approximately 16 Mb. The total amount of memory required is however mainly dictated by the analysis, since each run uses a large amount of memory in comparison to the sequence size. 

Below is a representation of the data storage implemented in UPPMAX. Storage in UPPMAX may not be exactly reflected by this structure since only scripts and small output files, no large intermediate results, will be uploaded to GitHub. In order to optimize memory usage, files which are deemed unnecessary and files which are temporary will be continuously deleted from storage. 


```
genome_analysis/
├── Analysis
│   ├── preprocessing
|   |   ├── Illumina_preprocessing_FastQC
|   |   ├── Illumina_preprocessing_Trimmomatic
|   |   ├── Illumina_evaluation_FastQC
|   |   └── BWA_file_conversion
│   ├── assembly
|   |   ├── flye
|   |   └── pilon
│   └── Structural_annotation
|       
|
├── code
│   ├── preprocessing
|   |   ├── BWA_file_conversion.sh
|   |   └── Illumina_trimmomatic_1.sh
│   ├── assembly
|   |   └── Assembly_Flye_1.sh
│   ├── structural_annotation
│   └── functional_annotation
│
└── data
    ├── metadata
    ├── raw_data
    └── trimmed_data
```