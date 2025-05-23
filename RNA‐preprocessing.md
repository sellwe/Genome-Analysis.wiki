The transcriptomic data is divided based on the two growth conditions: BH (nutrient rich medium), and Serum (nutrient poor medium) and i will later compare the expression of the two. Each of the conditions include three replicates, with forward and reverse reads, resulting in 6+6 files. Given the names, it seems as if the reads have already been trimmed. First i will run a quality check on all. 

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

All of these reports look similar. The graphs looks good with all Phred scores >30, but there are some other problems: 

The per tile sequence quality is not great for some, but should be due to the sequencing process. 

Per base sequence content can be bad due to some adapter content still remaining. 

Sequence length distribution being bad is likely due to the prior trimming process. 

Sequence duplication levels being bad is common for RNA data as some transcripts are more expressed than others. 

Overrepresented sequences could also be due to difference in expression, but could also be adapters remaining. 

As trimming is part of our assignment i will run the reads in Trimmomatic. Hopefully it will make them slightly better, but re-trimming should keep most of the reads the same. I used fairly strict trimming settings "ILLUMINACLIP:${ADAPTERS}:2:30:10 SLIDINGWINDOW:4:20 MINLEN:50". The sliding window and minlen settings are the same as for the DNA Illumina reads. The adapter settings will find and trim the adapters. It will allow for 2 mismatches in the adapter seed. If the adapter span both ends of the adapters (palindromes), trimmomatic will remove it as an adapter if the alignment score is above 30. For simple read ends the alignment threshold score for removal is 10. 

All of the quality summaries post reads are found below (a lot of scrolling). When looking at the quality of the same sample before and after my trimming they still look very much the same, so I dont think this trimming made any difference. The same warnings still remain as well. 

## One example of the amount of discarded reads:

BH sample 72 here:

Total reads pre trimming: 13756876 * 2 = 27513752

Surviving pairs post trimming: 13294279 * 2 = 26588558 Forward unpaired post trimming (R1): 282319 Reverse unpaired post trimming(R2): 132454

Total reads after trimming: 26588558 + 282319 + 132454 = 27003331

Discarded reads: 27513752 - 27003331 = 510421 which is 1.8%. 

1.8% is very low and this further indicates that the trimming had a minimal impact, i suspect its due to the reads were already pre-trimmed. 

So, the trimming doesnt increase the quality, and it didnt remove that many reads even with the relatively strict setting, so i could go either way, prioritizing either quality or quantity. I chose quantity here and continued with the pre-trimmed data for the RNA-mapping and differential expression analysis in order to keep as much information as possible and maximize the coverage depth. 

## FastQC results, after trimming

### BH
![image](https://github.com/user-attachments/assets/4c4db585-1cb2-42ef-8947-6d5670b2fe01)

![image](https://github.com/user-attachments/assets/e0b7611b-848a-4525-8141-0be0f5a7a60f)

![image](https://github.com/user-attachments/assets/2574da81-2bfe-439d-985d-586f19335d34)

![image](https://github.com/user-attachments/assets/222f416b-abb4-4def-b7b3-54603a97a008)

![image](https://github.com/user-attachments/assets/e18d94b3-48f7-4430-a011-546d0e27dabb)

![image](https://github.com/user-attachments/assets/7690aa89-0e4f-41d8-aafd-35c220b7c281)

![image](https://github.com/user-attachments/assets/e48c2e1f-0359-425f-b6e8-9c7e50b42a07)

![image](https://github.com/user-attachments/assets/59b89f0e-ce34-4216-9443-d78fbd811174)

![image](https://github.com/user-attachments/assets/94919eb9-4c2d-446b-98a7-906e958c4aef)

![image](https://github.com/user-attachments/assets/01bba2db-1441-475d-9138-47f37e804ec2)

![image](https://github.com/user-attachments/assets/c10ae518-a1c3-4849-907a-5ea392919795)

![image](https://github.com/user-attachments/assets/151c21ca-a26d-4dfd-932d-059c48257d16)

### Serum 
![image](https://github.com/user-attachments/assets/71dfeade-20ad-4bc6-b59c-30ff46c9d6d2)

![image](https://github.com/user-attachments/assets/977ecb10-bcff-4e49-89d7-e76af5cd57d5)

![image](https://github.com/user-attachments/assets/71aca545-784f-4a1c-9a99-bd2a6f02188a)

![image](https://github.com/user-attachments/assets/2abc1a30-cc10-438b-b76e-13ce2efb9ad4)

![image](https://github.com/user-attachments/assets/9fcfae26-fc8d-47db-9c64-bd34c2fa1a85)

![image](https://github.com/user-attachments/assets/70fc0dfd-d810-4827-82a7-98c57e684d67)

![image](https://github.com/user-attachments/assets/990c92d2-f287-46d4-a8f3-fedd0be97d53)

![image](https://github.com/user-attachments/assets/5920a6b4-1eb2-4548-94ea-571f2160d243)

![image](https://github.com/user-attachments/assets/dfaae03e-3ea5-49e6-8e92-9d0cfc5c37d7)

![image](https://github.com/user-attachments/assets/cb667182-e513-4a34-8245-4b8f476079fe)

![image](https://github.com/user-attachments/assets/8f219183-7b59-4279-940b-7bb36bf97a06)

![image](https://github.com/user-attachments/assets/59a2c136-a1d5-4346-837f-c9b7eff92630)



