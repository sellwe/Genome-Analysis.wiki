Im using MUMmerplot to compare my Canu assembly to the reference genome: https://www.ncbi.nlm.nih.gov/datasets/genome/GCF_900447735.1/

I had to convert the .ps file and convert it to pdf using ps2pdf mummer_output.ps, adn downloading it to my local machine. The result from mummerplot: 

![image](https://github.com/user-attachments/assets/79767ae3-2333-4a2c-9f58-e4ec487b9d43)

The alignment looks good! There are several red diagonals indicating proper alignment with the reference, both to the chromosome and longer plasmids, and a couple blue inverse diagonals which indicate that there are inversions in the assembly vs the reference genome. The scattered dots could be repeats, small inversions or very small plasmids. 


However, from the tigInfo file from the assembly:

![image](https://github.com/user-attachments/assets/199b3d3a-b530-4216-a3ba-8fb4191db40c)

Indicates that none of my contigs are circular (except for one suspected plasmid). This might also explain why my MUMmerplot looks a bit fragmented, instead of one contact diagonal line. This was apparently due to Canu v2.2, which has trouble assembling circular contigs. Canu v2.0 is better at this. For my original project plan i tried to run circlator to make my assembled contigs circular, and i tried to rerun the assembly using Canu 2.0, none of which worked unfortunately. This will make it hard to visually inspect the alignments with Arc. But, since the alignment still looks good even if its linear, my downstream analyses will not be affected. Hence, i will continue working with this assembly.  
