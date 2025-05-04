I created soft links to the paired-end transcriptomic data from: /proj/uppmax2025-3-3/Genome_Analysis/1_Zhang_2017/transcriptomics_data. The data is divided based on the two growth conditions: BH (nutrient rich medium), and Serum (nutrient poor medium) and i will later compare the expression of the two. Each of the conditions include three replicates, with forward and reverse reads, resulting in 6+6 files. Given the names, it seems as if the reads have already been trimmed. First i will run a quality check on all. 

## FastQC results

### BH
![image](https://github.com/user-attachments/assets/e2d6aa8c-9152-496a-8c1a-f019d5de7470)

![image](https://github.com/user-attachments/assets/e7743a23-38f1-46be-b695-2c56ad180e14)

![image](https://github.com/user-attachments/assets/84929eda-8839-46a4-b47a-db156aa08cda)

![image](https://github.com/user-attachments/assets/bcd8d2d4-4f00-4edf-b8ae-37ab825d8b4e)

![image](https://github.com/user-attachments/assets/b7866298-022e-48e2-bdcb-2233ebc4a66b)

![image](https://github.com/user-attachments/assets/756812ff-078d-4599-b499-e2d93969e656)


### Serum
![image](https://github.com/user-attachments/assets/3ae22bd1-63dd-430b-9eb1-4628bf80d2f5)

![image](https://github.com/user-attachments/assets/294db2eb-8498-4356-9a47-0b3cceab1c4a)

![image](https://github.com/user-attachments/assets/176a7dab-a2d7-452b-9822-cd47b4e91239)

![image](https://github.com/user-attachments/assets/02249e1c-857e-4d67-9508-805d188fabef)

![image](https://github.com/user-attachments/assets/845b7a2e-5399-4e67-9bc6-37f9dae1ea53)

![image](https://github.com/user-attachments/assets/ddfb665b-a64d-4ef4-960b-3a207a38bca0)

All of these reports look similar. The graph looks good but there are some problems. 

The per tile sequence quality is not great for some, but should be due to the sequencing process. 

Per base sequence content can be bad due to some adapter content still remaining. 

Sequence length distribution being bad is likely due to the prior trimming process. 

Sequence duplication levels being bad is common for RNA data as some transcripts are more expressed than others. 

Overrepresented sequences could also be due to difference in expression, but could also be adapters remaining. 

As trimming is part of our assignment i will run the reads in Trimmomatic. Hopefully it will make them slightly better, but re-trimming should keep most of the reads the same 



