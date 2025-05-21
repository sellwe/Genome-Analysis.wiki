In the R dataframe, sorting by top log2foldchange I got these top results:

![image](https://github.com/user-attachments/assets/4695bdd9-b198-4b1b-9fed-630999a1dae3)

Upregulated genes in this context (positive log2foldchange) means upregulated genes in the Serum group, while negative values are downregulated in the Serum group relative to the BH group. 

Which is in accordance with the paper, which found that genes involved in purine synthesis and especially purD, purH, purL were upregulated in Serum than in the nutrient rich BH medium. 

| Metric                          | Value     |
|--------------------------------|-----------|
| Total genes                    | 2733      |
| Significant genes              | 1210      |
| Fraction of significant genes  | 0.4427    |
| Percentage of significant genes| 44.27 %   |
| Upregulated genes in Serum     | 616       |
| Downregulated genes in Serum   | 594       |

The paper found that 27.8% of genes were differentially expressed. I got a higher fraction (44.27%) based on adjusted p-value < 0.001 and the|log2FoldChange| > 1 (the study used fold change <0.5 or >2 which is the same thing).
The paper used different methods than i did. Since i only used Canu on Pacbio reads for my assembly i might have more fregmented reads, whereas the study used PacBio reads, Illumina reads for polishing and MinION 2D reads with Spades for gap closure. If their assembly was more complete than mine that would impact the other downstream analyses. My fragmented genes might have inflated the DE expression analysis with false positves. 

## Plots

Simple MAplot: 

![image](https://github.com/user-attachments/assets/0f3209e0-dfe0-42cf-a672-c8b54899a8d7)

A similar observation can be made from this Volcano plot:

![image](https://github.com/user-attachments/assets/cae5bc46-f313-43a8-84d1-8290cfb39c63)


PC-analysis: 

![image](https://github.com/user-attachments/assets/53595195-18f4-4f60-b01f-f9895e1c1973)

Maybe not that informative here, it just shows that 100% of the variance is explained by one factor. We at least clearly see that the samples from the same conditions cluster together. 

Heatmap based on significant padj:

![image](https://github.com/user-attachments/assets/11c2f009-1878-4c99-bdc0-e723fbe633de)

Same thing here, clear division between the two conditions. 

