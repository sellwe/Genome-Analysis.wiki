DNA-short reads (Illumina short reads for the Illumina/Nanopore extra step) 

Output from the .html files: 
![image](https://github.com/user-attachments/assets/45f60891-baba-4148-8f00-d92611f01c3d)

![image](https://github.com/user-attachments/assets/4eff9971-96ca-4d2f-b791-ca488669c470)


![image](https://github.com/user-attachments/assets/a2d503d1-4a0e-4cd8-84b0-f265a5360146)

![image](https://github.com/user-attachments/assets/a3f97aee-1c13-4c47-a4c4-515c2ccf5dbf)


Both of these seem fine. There is 0 adapter content in either, no overrepresented sequence in either. The second file dips slightly into the yellow for per base sequence quality, but both fulfill the Q20 standard. 

Even if the FastQC-files looked good i decided to do light trimming on them anyways, as it seems to be a common practice, and i want to perform the test for the sake of experience. 

I ran trimmomatic first, then i ran fastqc again. For trimming with Trimmomatic i used the setting: SLIDINGWINDOW:4:20 MINLEN:50. It will look in a "sliding window" of 4 bp and trim the rest of that read if the window has a lower Phred score < 20. If this remaining trimmed read is smaller than 50, it will remove that read. 

Quality after trimming:

![image](https://github.com/user-attachments/assets/cc3f30b4-23ea-4c76-8d17-62facde43174)

![image](https://github.com/user-attachments/assets/86704389-cb5e-4a3b-a91e-3ddf74522fd3)

![image](https://github.com/user-attachments/assets/504d0dd2-8855-4dfd-99e2-189cfa4bbfe8)

![image](https://github.com/user-attachments/assets/a134f467-69c7-4806-879f-a96e35233225)

![image](https://github.com/user-attachments/assets/c0a1b221-a2c1-4c01-974e-1c6e86596085)

![image](https://github.com/user-attachments/assets/c6a7bdfd-b056-467f-ae02-c6ee50b7f574)

Now they look even better. We get a warning however: 

![image](https://github.com/user-attachments/assets/625f5a20-4aaf-4109-b483-fdb8329f8b92)

But this is expected, as these are probably the trimmed fragments, leading to variable "Sequence Length Distribution" with a few fragments being 50-89 bp long instead of 90bp. This is due to the setting SLIDINGWINDOW:4:20 MINLEN:50. As the rest looked fine i will keep using these trimmed files going forward with the analysis. 
