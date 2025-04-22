PacBio long reads with Canu. Quality from Quast: 

![image](https://github.com/user-attachments/assets/0c355b59-d52b-4f66-82a4-225fc16c763a)

The quality looks good. The longest contig is close to the size of the whole genome. I got 10 contigs in total, the other contigs indicate the plasmids. 

Compare to the article! 

Illumina (short) + Nanopore (long) with Spades after trimming. Quality from Quast: 

![image](https://github.com/user-attachments/assets/2c158f42-2b2a-4913-b2bd-062560885b6f)

It looks very bad compared to the Pacbio reads. The longest contig is very small, indicating that it hasnt captured the entire genome. It also gives many contigs, indicating that it hasnt been able to assemble the genome in total. I will try to rerun a new spades assembly on the raw, untrimmed data as they looked good to begin with. Hopefully that assembly will look better.

Untrimmed spades quality: 

![image](https://github.com/user-attachments/assets/8b09e387-accb-44c9-b41e-9055f5ed1ca8)

Still too many contigs, and the largest contig doesnt cover the genome. I will move forward with my Canu assembled Pacbio genome for further analysis

### Alignment/Quality control with MUMmerplot

I used this genome as a reference genome: https://www.ncbi.nlm.nih.gov/datasets/genome/GCF_900447735.1/ and i aligned it to my Canu assembled genome using PacBio reads. I had to convert the .ps file and convert it to pdf using ps2pdf mummer_output.ps, adn downloading it to my local machine. The result from mummerplot: 

![image](https://github.com/user-attachments/assets/79767ae3-2333-4a2c-9f58-e4ec487b9d43)

The alignment looks good! There are several red diagonals indicating proper alignment with the reference, and a couple blue inverse diagonals which indicate that there are inversions to the reference genome. The scattered 
