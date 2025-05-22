For gene annotation i used Prokka v.1.45-5b58020 on the Canu assembled PacBio contigs. Prokka will identify coding regions (CDS), which usually indicate protein coding genes, and if possible annotate their function. But it will also find rRNA, tRNA and tcRNA. My hope is that it will identify genes that are relevant for the difference between cells grown in human serum and BH in downstream transcriptomic analyses. 

### Prokka results

From the .txt output file: 

![image](https://github.com/user-attachments/assets/4c2a0933-e10e-4abb-a28f-aa992650724a)

This is very close to the study, which identified 3095 CDS. This indicates that the Canu assembly have high gene coverage. 

From the .gff output file we can derive how many CDS are found on each of the contigs:

![image](https://github.com/user-attachments/assets/c48c9908-711c-4e76-b680-9d75fa8e2493)

Most of the CDS are found on the largest contig (suspected chromosome)

Prokka did also annotate 1361 genes as "hypothetical proteins", which is 44% of the 3093 identified CDS. These found no good BLAST matches in the default databases (UniProtKB/Swiss-Prot) but it is also to be expected from prokaryotes, especially one like E.faecium which is not as well studied as say E.coli. If we wanted deeper understanding of the hypotheticals we could also Blast against larger non-curated databases or do manual curation. But for the scope of this experiment I moved forward with this annotation for the downstream differential expression analysis.  

