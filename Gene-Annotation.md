For gene annotation i used Prokka on the assembled PacBio reads 

### Prokka results

From the .txt file: 

![image](https://github.com/user-attachments/assets/4c2a0933-e10e-4abb-a28f-aa992650724a)

This compares to the study, where E-faecium has 3095 CDS. 

However, from the tigInfor file:

![image](https://github.com/user-attachments/assets/5914fcf4-0c95-4160-8027-59b8ec518694)

Indicates that none of my contigs are circular (except for one suspected plasmid). This is due to Canu v2.2. Apparently Canu v2.0 will try to make the contigs circular if possible. This wont have a large impact on the next analyses, where i map RNA data onto my genome. However, for my current task in order to align my genome to a reference genome, or a neighbouring species genome for synteny comparison, and visualizing with Act, having a linear genome will misalign them making visual comparison difficult. Similarly, the visual quality control with MUMmerplot will also skew if the genome isnt circular. Thus, I will try to run the program "Circlator" which will try to find overlapping sequences in my contigs and make it circular, starting with the dnaA-gene. If successful the MUMmerplot will look more correct, and I wont have to rerun my analyses in order to properly do visual comparisons in Act. 