Simple MAplot: 

![image](https://github.com/user-attachments/assets/0f3209e0-dfe0-42cf-a672-c8b54899a8d7)


In the R dataframe, sorting by top log2foldchange I got these top results:

![image](https://github.com/user-attachments/assets/4695bdd9-b198-4b1b-9fed-630999a1dae3)

Upregulated genes in this context (positive log2foldchange) means upregulated genes in the Serum group, while negative values are downregulated in the Serum group relative to the BH group. 

Which is in accordance with the paper, which found that genes involved in purine synthesis and especially purD, purH, purL were upregulated in Serum than in the nutrient rich BH medium. 

A similar observation can be made from this Volcano plot:

![image](https://github.com/user-attachments/assets/cae5bc46-f313-43a8-84d1-8290cfb39c63)

| Metric                          | Value     |
|--------------------------------|-----------|
| Total genes                    | 2733      |
| Significant genes (padj < 0.001 and | 1210      |
| log2FoldChange > 1 or < -1)     |           |
| Fraction of significant genes  | 0.4427    |
| Percentage of significant genes| 44.27 %   |
| Upregulated genes in Serum     | 616       |
| Downregulated genes in Serum   | 594       |

PC-analysis: 

![image](https://github.com/user-attachments/assets/53595195-18f4-4f60-b01f-f9895e1c1973)

Maybe not that informative here, it just shows that 100% of the variance is explained by one factor. 

Heatmap based on significant padj:

![image](https://github.com/user-attachments/assets/11c2f009-1878-4c99-bdc0-e723fbe633de)

