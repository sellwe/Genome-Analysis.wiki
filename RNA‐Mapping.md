I ran BWA on the raw "pre-trimmed" RNA data and my Canu assembly. 

It will map the forward and reverse reads for each sample to the assembly and produce .bam and .bam.bai files. The .bam files will together with the .gff file from Prokka be used for read counts in the next step. 

I ran samtools stats and samtools coverage on the bam files to look at the quality: 

On average, 98.65% of all RNA-reads were mapped to the genome 

BH 72:

![image](https://github.com/user-attachments/assets/41882ade-9b12-49fa-8f7a-e6da898c1adf)

% Reads mapped: 27116979 / (27116979 + 396773) * 100 = 98.56%

![image](https://github.com/user-attachments/assets/fbaf5b45-d1e9-4ec0-a82c-8799b2e9071e)

BH 73:

![image](https://github.com/user-attachments/assets/3d9a6b6e-448e-40dd-871b-8da07550b0fb)

% Reads mapped: 27018957 / (27018957 + 376351) * 100 = 98.63%

![image](https://github.com/user-attachments/assets/24bb2b66-602f-468c-a008-80f1af2aad19)

BH 74:
 
![image](https://github.com/user-attachments/assets/f76a2197-d2f5-497b-bb42-9b07e07d1478)

% Reads mapped: 24482454 / (24482454 + 345488) * 100 = 98.61%

![image](https://github.com/user-attachments/assets/36f2057c-a21d-4143-9304-35f2a19444b4)

Serum 69: 

![image](https://github.com/user-attachments/assets/a2da436f-236c-46b4-ab1b-1dc0a8cc9b31)

% Reads mapped: 25670893 / (25670893 + 470233) * 100 = 98.20%

![image](https://github.com/user-attachments/assets/64537c36-c5c3-482e-ab75-ec4881e159f2)

Serum 70:

![image](https://github.com/user-attachments/assets/5082529d-a19d-4a5f-a531-df5c55980004)

% Reads mapped: 28887560 / (28887560 + 497938) * 100 = 98.94%

![image](https://github.com/user-attachments/assets/c06b8092-30ef-4712-86de-0080c457c882)

Serum 71: 

![image](https://github.com/user-attachments/assets/f944ed9b-7c25-4f5f-8690-5aa11d8ffaac)

% Reads mapped: 27583077 / (27583077 + 294243) * 100 = 98.94%

![image](https://github.com/user-attachments/assets/c4d4038b-738f-4538-b828-f01aa4dbb98f)



