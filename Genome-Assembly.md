PacBio long reads with Canu. Quality from Quast: 

![image](https://github.com/user-attachments/assets/0c355b59-d52b-4f66-82a4-225fc16c763a)

The quality looks good. The longest contig is close to the size of the whole genome. The other contigs indicate the plasmids

Illumina (short) + Nanopore (long) with Spades after trimming. Quality from Quast: 

![image](https://github.com/user-attachments/assets/2c158f42-2b2a-4913-b2bd-062560885b6f)

It looks very bad compared to the Pacbio reads. The longest contig is very small, indicating that it hasnt captured the entire genome. I will try to rerun a new spades assembly on the raw, untrimmed data as they looked good to begin with. Hopefully that assembly will look better.

Untrimmed spades quality: 

![image](https://github.com/user-attachments/assets/8b09e387-accb-44c9-b41e-9055f5ed1ca8)

I will move forward with my Canu assembled Pacbio genome for further analysis


