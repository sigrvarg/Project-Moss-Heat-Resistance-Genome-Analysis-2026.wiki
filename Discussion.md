# Discussion

## Assembly Quality
From the N50 values from BUSCO ans QUAST, as well as the cumulative contig length plot, it can be seen that the assembly performed as well as could be expected. The total chromosome length is shorter than the one found in the article, meaning it is lower quality but is still to be expected. The assembly could therefore be said to have performed well. 

## Functional annotation 
The results from Deseq2 and eggNOGmapper showed that out of the top 15 differentially expressed genes, 7 either did not appear in the eggNOGmapper summary file at all or they did not have any description, GO annotations or KEGG pathways. This indicates that the eggNOGmapper run might not have produced the highest quality functional annotation. A better run might have correctly identified more functions.   

## Improvements
In the case of future further analysis, or in the case of redoing the analysis, The main change needed for this project would be to increase the quality of the functional annotation to match the DE analysis results better. A higher quality could lead to better functional annotation and a better understanding of the  

# Conclusion
Finally, this project set out to assemble chromosome 3 of the moss _Niphotrichum japonicum_, to perform functional annotation of this chromosome and finally to perform DE analysis of the genes expressed under heat stress. The project has reproduced the results of the original article, providing insight into the connection between gene expression and heat resistance in _Niphotrichum japonicum_.  