PacBio long reads with Canu. Quality from Quast: 

![image](https://github.com/user-attachments/assets/0c355b59-d52b-4f66-82a4-225fc16c763a)

![image](https://github.com/user-attachments/assets/a790aba3-913e-4e2a-bbdd-e36c5eba27d8)

One plasmid might be 200 bp long. The rest small contigs are under 100 bp. 

![image](https://github.com/user-attachments/assets/c55766c8-9711-4335-853f-0159736aa045)

![image](https://github.com/user-attachments/assets/1f83e30f-8429-400d-a74c-e77e9f783e56)

![image](https://github.com/user-attachments/assets/42652095-9174-4ab3-a0de-785f725eb2bf)

The quality looks good. The longest contig is  2762476 bp long, which is very close to the length of the chromosome in the study (2765010 bp). Mine might be longer due to repeats or difference in the assembly settings. I got 10 contigs in total, the other contigs indicate the plasmids. According to the study E.faecium has 6 plasmids. My additional 4 could be small repeats. Or, my reads might have broken the plasmids apart due to assembly settings. Maybe not enough scaffolding? The N50 is also the same as the longest contig (2762476), which means that the longest contig is also the shortest contig required to sum up to 50% of the assembly. And the L50 = 1 indicate similarly that only 1 contig is needed to cover 50% of the genome. 

Illumina (short) + Nanopore (long) with Spades after trimming. Quality from Quast: 

![image](https://github.com/user-attachments/assets/2c158f42-2b2a-4913-b2bd-062560885b6f)

It looks very bad compared to the Pacbio reads. The longest contig is very small, indicating that it hasnt captured the entire genome. It also provides many contigs, indicating that it hasnt been able to assemble the genome in total. I will try to rerun a new spades assembly on the raw, untrimmed data as they looked good to begin with. Hopefully that assembly will look better.

Untrimmed spades quality: 

![image](https://github.com/user-attachments/assets/8b09e387-accb-44c9-b41e-9055f5ed1ca8)

Still too many contigs, and the largest contig doesnt cover the genome. I will move forward with my Canu assembled Pacbio genome for further analysis.

### Alignment/Quality control with MUMmerplot

I used this genome as a reference genome: https://www.ncbi.nlm.nih.gov/datasets/genome/GCF_900447735.1/ and i aligned it to my Canu assembled genome using PacBio reads. I had to convert the .ps file and convert it to pdf using ps2pdf mummer_output.ps, adn downloading it to my local machine. The result from mummerplot: 

![image](https://github.com/user-attachments/assets/79767ae3-2333-4a2c-9f58-e4ec487b9d43)

The alignment looks good! There are several red diagonals indicating proper alignment with the reference, both to the chromosome and longer plasmids, and a couple blue inverse diagonals which indicate that there are inversions in the assembly vs the reference genome. The scattered dots could be repeats, small inversions or very small plasmids. 
