Project plan Genome analysis of heat resistance of moss.

can do trimomatic and short reads simultaneously fro ex

hiC after all basics
trim only short reads

questions for project plan: 
What is the aim of your project? What question(s) do you want to answer with your
research?
● What type of analyses will you perform in order to answer these questions? And in
which order? Which softwares will you use? Are there any time bottlenecks? If so,
can you identify any analyses that will require longer times?
● What is the time frame for your project? Can you define some time checkpoints for
when you should have finished certain analyses? When do you need to have finished
running all the softwares so you can start to analyse the data?
● What types of data will you be handling? How much space do you need in order to
store the data? (You might not know that in advance, but pay attention to this as you
work and manage your available space!)
● How will you organize your data? (see “Project Organization”)

Software: 

Reads preprocessing:
    FASTQ on 


Genome assembly +  polish: 
    - Nanopore: Flye, 
    - Improvement? : Polish with Illumina reads,  Pilon?
    - Assembly masking? because Nic mentioned? useful in de novo assembly to mask repeat regions: Repeatmasker

Assembly quality assement:
    BUSCO and Quast

Structural annotation:  (for these have to use them, or they are listed for eucaryotes)
    BRAKER3

Functional annotation:
    EggNOGmapper

Differential expression, DE, analysis + comparisons:
    mapping?: BWA or STAR
    DESeq2- r package

Visualize?
    ... probably IGV since it compares short reads to long reads and also genomic annotation- all things which will be in the results.

Genome scaffolding:
    HiC: damtools or Picard to filter out secondary alignments and mark optical duplicates, for scaffolding use Yahs
    
[text](https://canva.link/5khtd8vj5pzonix)
genome analysis/
|—— analysis
|   |—— preprocessing
|   |—— genome_assembly
|   |—— structural_annotation
|
|—— code
|   |—— preprocessing
|   |—— genome_assembly
|   |—— structural_annotation
|—— data
    |——metadata
    |
    |—— raw data
    |
    |—— trimmed data