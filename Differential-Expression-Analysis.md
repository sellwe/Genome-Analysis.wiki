For the differential expression analysis, we want to see if the gene expression is different between the two categories: nutrient rich BH and nutrient poor serum. The goal is to identify genes that help E.faecium survive in human serum, so we are interested in finding genes that are upregulated. I did this by using DESeq2 in R. Im using the read counts data from HTSeq. I also merged them with the .tsv output file from Prokka, in order to add the functional annotation for each CDS in the same dataframe.   

## Differential expression

In order to find out the expression difference between the two classes i merged the replicates from the same growth conditions together. 3 BH and 3 Serum.

For determining the significanty differentially expressed genes i used adjusted p-value < 0.001 and the |log2FoldChange| > 1. The adjusted p-value (or q-value) is used for statistical significance. padj is the corrected p-values for multiple testing methods such as FDR correction with Benjamin-Hochberg, or even Bonferroni correction. With FDR-correction the q-value is calculated by ranking the genes based on their simple p-values from smaller to larger, and take this rank of significance into consideration in the equation. If we used the simple p-value and threshold 0.05 we would get 5% false positives for thousands of genes, which is unwanted for this magnitude of analysis.

log2foldchange is the difference in expression between the two conditions. Here it is based on the expression of serum relative to bh, meaning that log2F > 0 the gene is upregulated in serum, and log2F < 0 the gene is downregulated in serum. log2FC is the most biologically relevant metric in differential expression, but it doesnt say anything about the statistical power (the study used fold change <0.5 or >2, which is mathematically the same thing). 

| Metric                                                | Value     |
|-------------------------------------------------------|-----------|
| Total genes                                           | 2733      |
| Significant DE genes (padj < 0.001, abs(log2FC) > 1)  | 1210      |
| Percentage of significant DE genes                    | 44.27 %   |
| # Upregulated genes in Serum                          | 616       |
| # Downregulated genes in Serum                        | 594       |

The paper found that 27.8% of genes were differentially expressed. Interestingly, i got a higher fraction (44.27%) based on the same significance level (padj < 0.001, |log2FC| > 1). 
This could be due to difference in methods used. Since i only used Canu on Pacbio reads for my assembly i might have more fragmented reads, whereas the study used PacBio reads, Illumina reads for polishing and MinION 2D NanoPore reads with Spades for plasmid gap closure. If their assembly was more complete than mine that would impact the other downstream analyses. My fragmented genes might have inflated the DE expression analysis with false positves. 

## Clustering

PC-analysis: 

![image](https://github.com/user-attachments/assets/53595195-18f4-4f60-b01f-f9895e1c1973)

The Principle Component Analysis shows clear clustering of the two conditions, with 100% of the variance attributed to the growth conditions. This shows that there are no other factors playing a role, and indicating that the study was well structured. 

Heatmap:

![image](https://github.com/user-attachments/assets/11c2f009-1878-4c99-bdc0-e723fbe633de)

The heatmap was based on the top30 genes sorted on padj. Same thing is seen here, clear division between the samples in BH and serum. 

## Plots

Simple MAplot: 

![image](https://github.com/user-attachments/assets/0f3209e0-dfe0-42cf-a672-c8b54899a8d7)

The MAplot (default settings) shows high differential expression 

A similar observation can be made from this Volcano plot:

![image](https://github.com/user-attachments/assets/cae5bc46-f313-43a8-84d1-8290cfb39c63) 

The volcano plot uses both padj and log2FC for significance. Here we see that many of the most upregulated genes in the serum condition (positive log2FC) belong to the pur gene family. This is in accordance with the paper, which found that the most differentially expressed genes when growing in human serum was genes involved in purine biosynthesis, and especially purD, purH, purL, which were upregulated in serum. 

In the resulting R dataframe, if we only sorting by top log2foldchange (and not padj) I got these top results:

![image](https://github.com/user-attachments/assets/4695bdd9-b198-4b1b-9fed-630999a1dae3)

Where we see the same thing. The most biologically relevant differentially expressed genes are in the pur gene family. This is also in accordance with the broader literature, showing that purine synthesis is crucial for bacteria to grow in human serum. And in many cases, having the ability to synthesize nucleotides is also linked to virulence in other bacterial species. The authors propose that this pathway are among protentional targets for development of new antibiotics as it is vital for growth in the human bloodstream. 

In conclusion, i found a higher amount of differentially expressed genes than the study. But i did identify similar genes and genes from similar gene families as the most significant and biologically relevant to the study. 
