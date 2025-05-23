Read counting is done with HTSeq, using each samples .bam files containing the RNA malignment to the genome produced by the BWA, and the .bff annotation file from Prokka. HTseq gives the number of reads that were mapped to each CDS in every sample. For HTSeq i used the setting "-s yes" as the RNA-seqs are strand specific (aligned to the same strand as the assembly).  

HTSeqs output will look something like:

![image](https://github.com/user-attachments/assets/7566fa25-0a48-4c22-a02c-1e283de3b82d)

Giving the raw counts per gene. In order to visualize the distribution of reads per gene across all of the samples within each condition I plotted histograms in R: 

![image](https://github.com/user-attachments/assets/bcee0765-b617-4083-b17b-16520dc9627e)

![image](https://github.com/user-attachments/assets/973f7dbf-741b-490b-a16b-d90a6e197a36)

As we see there is a huge spread as there are few genes that are very highly expressed and the majority has below 10.000 counts. 

log10 transformation helps visualizing the spread better (log10+1 to include genes with 0 counts): 

![image](https://github.com/user-attachments/assets/e4ba96bd-5e1d-452b-b63d-9ce33bed2448)

![image](https://github.com/user-attachments/assets/e69473a8-f229-4983-a5c5-e479c48e9252)

As we can see, there are many genes with low expression that end up in the bins that have 0-10 counts:

Except for the bins with very low expression, the count distribution pretty much follows a normal distribution. Most genes have around 1.000-10.000 counts, and a few are heavily expressed at > million counts. But still we see that many genes expressed less than 10 counts. 

Percentage of genes with more than 1 count:

![image](https://github.com/user-attachments/assets/a2219c0e-2658-477b-9be6-7cd38b04d158)

Percentage of genes with more than 10 counts: 

![image](https://github.com/user-attachments/assets/c183740b-37bd-48b3-893b-5a890aefcaa9)

For the differential expression analysis these will be filtered out. I will use a threshold of genes with minimum of 10 reads in at least three replicates, which is common practice in order to reduce noise. 