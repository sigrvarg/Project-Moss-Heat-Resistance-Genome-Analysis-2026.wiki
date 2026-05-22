# Results

## Introduction
The results section presents the main findings of the project through graphs, summary tables and numerical output. The main analysis steps covered are reads preprocessing, genome assembly evaluation, functional annotation, differential expression, DE, analysis as well as the extra analysis assembly evaluation with mercury. 

## Read Preprocessing FASTQC
The initial quality assessment was performed with FastQC, 0.12.1-Java-17. FastQC is used for evaluation of reads for quality control. Here the FastQC results for chromosome 3 forward read 1, sample control 1 forward read 1 and heat treated sample 1 forward read 1 are presented before and after trimming for easy comparability. 

### Chromosome 3
<div align="center">
  <table>
    <tr>
      <td align="center" style="padding:20px;">
        <img
          src="https://github.com/user-attachments/assets/3b3c8170-099e-4001-be0e-ef3611d2dbbe" 
          alt="Image 1"
          width="500"><br>
        <b>a)</b> Chromosome 3 forward read 1 pre trimming.
      </td>
      <td align="center" style="padding:20px;">
        <img
          src="https://github.com/user-attachments/assets/8f969b01-56a8-4e82-8ba1-3d67dd6e5458" 
          alt="Andra bilden"
          width="500"><br>
        <b>b)</b> Chromosome 3 forward read 1 post trimming.
      </td>
    </tr>
  </table>
</div>

### Control sample 1
<div align="center">
  <table>
    <tr>
      <td align="center" style="padding:20px;">
        <img
          src="https://github.com/user-attachments/assets/14be258e-3cad-4d49-be5f-1be67606b055"  
          alt="Image 2"
          width="500"><br>
        <b>a)</b> Sample control 1 forward read 1 pre trimming.
      </td>
      <td align="center" style="padding:20px;">
        <img
          src="https://github.com/user-attachments/assets/6772b0f5-53d7-4e52-ac8d-21f1481d9ef8"
          alt="Andra bilden"
          width="500"><br>
        <b>b)</b> Sample control 1 forward read 1 post trimming.
      </td>
    </tr>
  </table>
</div>

### Heat treated sample 1
<div align="center">
  <table>
    <tr>
      <td align="center" style="padding:20px;">
        <img
          src="https://github.com/user-attachments/assets/610a4d84-4dfe-4c97-a1c9-13822674285f" 
          alt="Image 3"
          width="500"><br>
        <b>a)</b> Sample heat 1 forward read 1 pre trimming.
      </td>
      <td align="center" style="padding:20px;">
        <img
          src="https://github.com/user-attachments/assets/11539c76-ea3c-4925-85d3-3edfa7ad27ef"
          alt="Andra bilden"
          width="500"><br>
        <b>b)</b> Sample heat 1 forward read 1 post trimming.
      </td>
    </tr>
  </table>
</div>

## Reads Trimming
### From Trimmomatic, the following number of reads were trimmed. For simplicity, 2 of the 6 RNA samples have been included 

| Sample | Reads trimmed |
| --- | --- |
| chr3 forward F1 | 242 919 |
| Control 1 | 425 970 |
| Heat 1 | 405 302 |

# Genome Assembly Evaluation
The assembled genome was evaluated in several ways. Measures of assembly quality and visualization is used to evaluate and explain the results of the project. Here the evaluation results from Flye, 2.9.6-GCC-13.3.0, are displayed in a graph showing the contig assembly.  

## Flye assembly

### Table describing DNA long reads assembly metrics for assembly with Flye:
| seq_name | length | cov. | circ. | repeat | mult. | alt_group | graph_path |
|---|---:|---:|:---:|:---:|---:|:---:|---|
| contig_2 | 5054216 | 598 | N | N | 1 | * | 2,31,-32,31,-32,31,-32,31 |
| contig_45 | 2967182 | 601 | N | N | 1 | * | *,45,91,-92,-91 |
| contig_35 | 1477378 | 567 | N | N | 1 | * | 35,* |
| contig_50 | 1014908 | 605 | N | N | 1 | * | 50,58 |
| contig_5 | 970270 | 594 | N | N | 1 | * | 5,94,-95,-94 |
| contig_11 | 854722 | 612 | N | N | 1 | * | 11,1 |
| contig_4 | 415380 | 590 | N | N | 1 | * | -93,3,-93,4,48,-49,48,-49,48 |
| contig_37 | 87042 | 268 | N | N | 1 | * | *,37,-39 |
| contig_6 | 64699 | 160 | N | N | 1 | * | *,6,* |
| contig_51 | 43561 | 422 | N | N | 1 | * | *,51,* |
| contig_34 | 31075 | 304 | N | N | 1 | * | 34 |
| contig_40 | 13067 | 291 | N | N | 1 | * | *,40,* |
| contig_38 | 10955 | 328 | N | N | 1 | * | *,38,* |
| contig_56 | 8083 | 856 | N | N | 1 | * | 56,58 |
| contig_33 | 4645 | 154 | N | N | 1 | * | 33 |
| contig_20 | 3701 | 156 | N | N | 156 | * | *,20,* |
| contig_19 | 3136 | 206 | N | N | 206 | * | *,19,* |
| contig_15 | 2389 | 120 | N | N | 120 | * | *,15,* |


### Figure showing the assembly generated from Flye visualized as a graph generated with Bandage.
<div align="center">
  <img 
    src="https://github.com/user-attachments/assets/91a166f8-79e4-4d04-bdb9-3d9c99be1f32"
    width="450"
    alt="Image 4">
  <br>
  <b>a)</b> Assembly evaluation graph of contigs visualized in Bandage. 
</div>

## Pilon Polishing
Pilon was run locally on a laptop since the UPPMAX project was not available at the time. The slurm that would have been used is available under the Code section.

## BUSCO 
### Table over the main BUSCO statistics:

| BUSCO statistics|  |
| --- | --- |	   
|	37, 8.7%	| Complete BUSCOs (C)		|	   
|	31, 7.3% 	| Complete and single-copy BUSCOs (S)	 |  
|	6, 1.4%	| Complete and duplicated BUSCOs (D)	 |  
|	2, 0.5%	| Fragmented BUSCOs (F)			  | 
|	386, 90.8%	| Missing BUSCOs (M)			|   
|	425	| Total BUSCO groups searched	|

## Quast
### Report file from QUAST run

| Statistics without reference | pilon |
|---|---:|
| # contigs | 18 |
| # contigs (>= 0 bp) | 18 |
| # contigs (>= 1000 bp) | 18 |
| # contigs (>= 5000 bp) | 14 |
| # contigs (>= 10000 bp) | 13 |
| # contigs (>= 25000 bp) | 11 |
| # contigs (>= 50000 bp) | 9 |
| Largest contig | 5,065,526 |
| Total length | 13,052,022 |
| Total length (>= 0 bp) | 13,052,022 |
| Total length (>= 1000 bp) | 13,052,022 |
| Total length (>= 5000 bp) | 13,038,140 |
| Total length (>= 10000 bp) | 13,030,032 |
| Total length (>= 25000 bp) | 13,006,050 |
| Total length (>= 50000 bp) | 12,931,295 |
| N50 | 2,972,832 |
| N90 | 857,409 |
| auN | 3,032,943 |
| L50 | 2 |
| L90 | 6 |
| GC (%) | 41.68 |
| Mismatches | – |
| # N's per 100 kbp | 0 |
| # N's | 0 |

### Cumulative length plot

### Figure showing the cumulative length of contigs, how the length of each contig contributes to the total assembly length. 

<div align="center">
  <img 
    src="https://github.com/user-attachments/assets/eabb8861-57b9-4b17-9489-d1fddd2f0d70" 
    width="450"
    >
  <br>
  <b>a)</b> Cumulative length of contigs after Pilon genome polishing, from Quast quality assessment. 
</div>

## RepeatMasker

### Table over genome summary statistics from RepeatMasker

| Metric | Value |
|---|---:|
| File name | pilon.fasta |
| Sequences | 18 |
| Total length | 13,052,022 bp |
| Length excl. N/X-runs | 13,052,022 bp |
| GC level | 41.68% |
| Bases masked | 2,025,972 bp |
| Bases masked (%) | 15.52% |

### Table over RepeatMasker content

| Element | Number | Occupied length (bp) | Percentage |
|---|---:|---:|---:|
| Retroelements | 246 | 386,539 | 2.96% |
| └─ SINEs | 0 | 0 | 0.00% |
| └─ Penelope | 0 | 0 | 0.00% |
| └─ LINEs | 0 | 0 | 0.00% |
| └─ LTR elements | 246 | 386,539 | 2.96% |
| &nbsp;&nbsp;&nbsp;&nbsp;└─ BEL/Pao | 0 | 0 | 0.00% |
| &nbsp;&nbsp;&nbsp;&nbsp;└─ Ty1/Copia | 7 | 4,906 | 0.04% |
| &nbsp;&nbsp;&nbsp;&nbsp;└─ Gypsy/DIRS1 | 239 | 381,633 | 2.92% |
| &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;└─ Retroviral | 0 | 0 | 0.00% |
| DNA transposons | 93 | 69,360 | 0.53% |
| └─ hobo-Activator | 0 | 0 | 0.00% |
| └─ Tc1-IS630-Pogo | 74 | 38,770 | 0.30% |
| └─ En-Spm | 0 | 0 | 0.00% |
| └─ MULE-MuDR | 0 | 0 | 0.00% |
| └─ PiggyBac | 0 | 0 | 0.00% |
| └─ Tourist/Harbinger | 0 | 0 | 0.00% |
| └─ Other (Mirage, P-element, Transib) | 0 | 0 | 0.00% |
| Rolling-circles | 0 | 0 | 0.00% |
| Unclassified | 4,147 | 1,570,073 | 12.03% |
| Total interspersed repeats | – | 2,025,972 | 15.52% |
| Small RNA | 0 | 0 | 0.00% |
| Satellites | 0 | 0 | 0.00% |
| Simple repeats | 0 | 0 | 0.00% |
| Low complexity | 0 | 0 | 0.00% |

## Hisat2 RNA mapping
Table over the percentage of reads mapped to the genome using Hisat2. 

| Sample | % Mapped Reads |
| --- | --- |
| Control 1 | 9.4% |
| Control 2 | 7.63% |
| Control 3 | 7.83% |
| Heat 1 | 8.23% |
| Heat 2 | 8.04% |
| Heat 3 | 8.69% |

## BRAKER3
The total number of genes found in the BRAKER3 run was 2612. Since the assembly length for the chromosome is 13052022, this results in a gene density of 200.1. In the original article, the genome had a gene density of 143.9. Since this is a gene dense chromosome, this could be reasonable.  

## Functional annotation
### eggNOG annotations summary:

| Gene ID | Regulation | Gene Function | 
| --- | --- | --- |
| g721 | Downregulated | nucleobase-ascorbate transporter | 
| g1324 | Downregulated | - | 
| g692 | Downregulated | Remorin-like | 
| g1530 | Downregulated | Belongs to the ABC transporter superfamily. ABCG family. PDR (TC 3.A.1.205) subfamily |
| g68 | Downregulated | Myb family transcription factor |
| g1326 | Downregulated | No apical meristem (NAM) protein | 
| g218 | Upregulated | - | 
| g1632  | Upregulated | YGGT family | 
| g205 | Upregulated | - | 
| g19 | Upregulated| Cell Division | 
| g1230 | Upregulated | - | 
| g1055 | Upregulated | - | 
| g841 | Upregulated | Belongs to the heat shock protein 70 family | 
| g816 | Upregulated | - | 
| g77 | Upregulated | - | 

## FeatureCounts
Table showing the statistical output of RNA feature counts for each sample. 

| Category | Sample1 | Sample2 | Sample3 | Sample4 | Sample5 | Sample6 |
|---|---:|---:|---:|---:|---:|---:|
| Assigned | 1,501,879 | 1,270,677 | 1,325,787 | 1,324,749 | 1,297,095 | 1,491,729 |
| Unassigned_Unmapped | 19,450,694 | 20,004,167 | 20,529,225 | 20,216,671 | 19,629,519 | 20,039,725 |
| Unassigned_Read_Type | 0 | 0 | 0 | 0 | 0 | 0 |
| Unassigned_Singleton | 0 | 0 | 0 | 0 | 0 | 0 |
| Unassigned_MappingQuality | 0 | 0 | 0 | 0 | 0 | 0 |
| Unassigned_Chimera | 0 | 0 | 0 | 0 | 0 | 0 |
| Unassigned_FragmentLength | 0 | 0 | 0 | 0 | 0 | 0 |
| Unassigned_Duplicate | 0 | 0 | 0 | 0 | 0 | 0 |
| Unassigned_MultiMapping | 426,132 | 330,913 | 345,101 | 407,991 | 344,949 | 335,518 |
| Unassigned_Secondary | 0 | 0 | 0 | 0 | 0 | 0 |
| Unassigned_NonSplit | 0 | 0 | 0 | 0 | 0 | 0 |
| Unassigned_NoFeatures | 130,839 | 153,446 | 125,868 | 129,805 | 119,849 | 158,105 |
| Unassigned_Overlapping_Length | 0 | 0 | 0 | 0 | 0 | 0 |
| Unassigned_Ambiguity | 25,054 | 28,804 | 33,262 | 30,063 | 29,290 | 27,333 |
## De analysis 

### Heatmap
Figure showing the expression level of all genes classified as relevant. Genes are divided into control samples and heat treated samples.

<img width="450" height="500" alt="Heatmap_significant_genes_3" src="https://github.com/user-attachments/assets/63dcaa0c-1912-4c17-b8a6-83c581156dff" />

### Dispersion plot
Figure showing the degree of variation between biological replicates in relation to the dispersion trend.
<img width="500" height="300" alt="Dispersion_plot_2" src="https://github.com/user-attachments/assets/ebc6556a-88b5-44d3-b62e-b7162b9a132b" />

### MA plot
Figure showing how gene expression changes between conditions compared to the expression level. 
<img width="700" height="500" alt="MA_plot_8" src="https://github.com/user-attachments/assets/c15322b5-1a44-4d09-a1ab-353758d00880" />

### Volcano plot
Figure showing the differential expression of specific genes through logFold change.
<img width="600" height="500" alt="Volcano_plot_2" src="https://github.com/user-attachments/assets/52696492-587d-42f4-b2c5-b20913a17931" />

### PCA plot
Figure showing differences between samples.

<img width="600" height="500" alt="PCA_plot_2" src="https://github.com/user-attachments/assets/3c082893-ce51-48e4-acc7-efad858e3f41" />

## Extra Analysis: Assembly evaluation with Mercury
mercury:

<img width="450" height="350" alt="merqury_result pilon spectra-cn fl" src="https://github.com/user-attachments/assets/8376dbe2-dfdd-4b5d-b3a8-2f90a26940e8" />

<img width="450" height="350" alt="merqury_result pilon spectra-cn ln" src="https://github.com/user-attachments/assets/3e6f8072-3cd6-4a0c-bcde-6184caa3a09c" />

<img width="450" height="350" alt="merqury_result pilon spectra-cn st" src="https://github.com/user-attachments/assets/f0256b51-b6cd-40df-a8d0-a856ff5f63da" />

<img width="450" height="350" alt="merqury_result spectra-asm fl" src="https://github.com/user-attachments/assets/bdc74246-8c6e-47c2-81c7-e059437cc1d9" />
<img width="450" height="350" alt="merqury_result spectra-asm ln" src="https://github.com/user-attachments/assets/f1bd9b3b-6ac8-45b8-835a-5b8be885939f" />
<img width="450" height="350" alt="merqury_result spectra-asm st" src="https://github.com/user-attachments/assets/3fb57e57-99df-4447-bcab-bb7d5acd66f5" />











