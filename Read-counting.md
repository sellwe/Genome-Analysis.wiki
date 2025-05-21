Read counting is done with htseq, using the each samples .bam file produced by the bwa RNA mapping, and the single .bff file from the Prokka gene annotation. HTseq gives the number of reads that were mapped to each CDS in every sample as seen below. Now i want to know if the mapping between the groups are different (Differential Expression comparison), so i will transfer my data into R and run the next final analysis there. 

Percentage of genes with more than 1 count:

![image](https://github.com/user-attachments/assets/a2219c0e-2658-477b-9be6-7cd38b04d158)

Percentage of genes with more than 10 counts: 

![image](https://github.com/user-attachments/assets/c183740b-37bd-48b3-893b-5a890aefcaa9)


Results BH:

![image](https://github.com/user-attachments/assets/7566fa25-0a48-4c22-a02c-1e283de3b82d)

![image](https://github.com/user-attachments/assets/bcee0765-b617-4083-b17b-16520dc9627e)

![image](https://github.com/user-attachments/assets/e4ba96bd-5e1d-452b-b63d-9ce33bed2448)

Results Serum: 

![image](https://github.com/user-attachments/assets/2f5cc35a-d5f0-429e-a115-15ce4f2d0641)

![image](https://github.com/user-attachments/assets/973f7dbf-741b-490b-a16b-d90a6e197a36)

![image](https://github.com/user-attachments/assets/e69473a8-f229-4983-a5c5-e479c48e9252)