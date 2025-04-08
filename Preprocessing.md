DNA-short reads (Illumina short reads for the Illumina/Nanopore extra step) 

Output from the .html files: 

Filename | E745-1_1.fq.gz

File type | Conventional base calls

Encoding | Illumina 1.5

Total Sequences | 1666667

Sequences flagged as poor quality | 0

Sequence length | 90

%GC | 37

![image](https://github.com/user-attachments/assets/4eff9971-96ca-4d2f-b791-ca488669c470)


Filename | E745-1_2.fq.gz

File type | Conventional base calls

Encoding | Illumina 1.5

Total Sequences | 1666667

Sequences flagged as poor quality | 0

Sequence length | 90

%GC | 37

![image](https://github.com/user-attachments/assets/a3f97aee-1c13-4c47-a4c4-515c2ccf5dbf)


Both of these seem fine. There is 0 adapter content in either, no overrepresented sequence in either. The second file dips slightly into the yellow for per base sequence quality, but both fulfill the Q20 standard. 

Even if the FastQC-files looked good i decided to do light trimming on them anyways, as it seems to be a common practice, and i want to perform the test for the sake of experience. 

I ran trimmomatic first, then i ran fastqc again on the paired files. For trimming with Trimmomatic i used the setting: SLIDINGWINDOW:4:20 MINLEN:50. It will look in a "sliding window" of 4 bp and trim the rest of that read if the window has a lower Phred score < 20. If this remaining trimmed read is smaller than 50, it will remove that read. 

After trimming:

Filename | E745_R1_paired_trimmed.fq.gz
File type | Conventional base calls
Encoding | Illumina 1.5
Total Sequences | 1466331
Sequences flagged as poor quality | 0
Sequence length | 50-90
%GC | 37

![image](https://github.com/user-attachments/assets/86704389-cb5e-4a3b-a91e-3ddf74522fd3)


Filename | E745_R2_paired_trimmed.fq.gz

File type | Conventional base calls
Encoding | Illumina 1.5
Total Sequences | 1466331
Sequences flagged as poor quality | 0
Sequence length | 50-90
%GC | 37

![image](https://github.com/user-attachments/assets/a134f467-69c7-4806-879f-a96e35233225)

Now they look even better. We get a warning however: 

![image](https://github.com/user-attachments/assets/625f5a20-4aaf-4109-b483-fdb8329f8b92)

But this is expected, as these are probably the trimmed fragments, leading to variable "Sequence Length Distribution" with a few fragments being 50-89 bp long instead of 90bp. This is due to the setting SLIDINGWINDOW:4:20 MINLEN:50. As the rest looked fine i will keep using these trimmed files going forward with the analysis. 
