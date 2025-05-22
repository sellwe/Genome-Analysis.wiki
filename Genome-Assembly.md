To assemble the genome of E.faecium i used two different assembly methods, Canu using PacBio long reads, and Spades using Nanopore long reads+Illumina short reads. I did not perform any preprocessing on the long reads, they are either raw or already processed for us. With the help of a Quast quality check i want to compare the two methods and choose which assembly to use in downstream analyses. 

# PacBio long reads with Canu v2.2

Quality from Quast: 

![image](https://github.com/user-attachments/assets/0c355b59-d52b-4f66-82a4-225fc16c763a)

![image](https://github.com/user-attachments/assets/a790aba3-913e-4e2a-bbdd-e36c5eba27d8)

![image](https://github.com/user-attachments/assets/c55766c8-9711-4335-853f-0159736aa045)

![image](https://github.com/user-attachments/assets/1f83e30f-8429-400d-a74c-e77e9f783e56)

![image](https://github.com/user-attachments/assets/42652095-9174-4ab3-a0de-785f725eb2bf)

The quality looks good. I only got 10 contigs and the longest contig is 2762476 bp long, which is very close to the length of the chromosome in the study (2765010 bp), indicating a near complete assembly. Mine might be longer due to repeats or difference in the assembly settings. From the nx graph we see that one plasmid might be 200 kbp bp long. The rest small contigs are under 100 kbp. 

We can also look at the .tigInfo file from the assembly to see the lengths of the contigs:

![image](https://github.com/user-attachments/assets/fdb400ef-0208-401c-8194-8171b0e96643)

I got 10 contigs in total, 1 is suspected to be the chromosome, the other 9 contigs indicate the plasmids or fragmented contigs. The study identified 6 plasmids in comparison. My additional 4 could be small repeats. Or, my reads might have broken the plasmids apart due to assembly settings. Maybe not enough scaffolding or polishing? I will later do plasmid identification to see if the assembly identified the same plasmids as the study.

The N50 is also the same as the longest contig (2762476), which means that the longest contig is also the only ("shortest") contig required to sum up to 50% of the assembly. And the L50 = 1 indicate similarly that only 1 contig is needed to cover 50% of the genome.

# Illumina short reads + Nanopore long reads with Spades v.3.15.5, post trimming (Extra step) 

Quality from Quast: 

![image](https://github.com/user-attachments/assets/2c158f42-2b2a-4913-b2bd-062560885b6f)

It immediately looks very bad compared to the Pacbio reads. I got 83 contigs (some of which as 0bp long it seems), indicating a very fragmented assembly. The longest contig is only 559726bp, indicating that it hasnt captured the entire chromosome. The L50 tells us that it needed 4 contigs to cover 50% of the genome. As i previously did my own triming on the Illumina reads, i wanted to see if running the assembly on the raw reads would yield better results. 

Untrimmed spades quality: 

![image](https://github.com/user-attachments/assets/8b09e387-accb-44c9-b41e-9055f5ed1ca8)

But it still looks similar. Slightly fewer contigs, but still an L50 of 4. The longest contig is even shorter than before. These results indicate to me that its the Nanopore sequencing was not as successful as the PacBio sequencing. Based on these results it appears as if Canu using Pacbio reads was superior at assembling the genome, and I will move forward with the my Canu assembled genome in downstream analyses. One interesting follow up analysis would be to use my trimmed Illumina reads to polish the Canu assembly, mimicking what the authors of the study did. 

