Workflow/Lab-book

7/4
DNA preprocessing:
FastQC for Illumina reads. Two Illumina DNA-files in /proj/uppmax2025-3-3/Genome_Analysis/1_Zhang_2017/genomics_data/Illumina:

E745-1.L500_SZAXPI015146-56_1_clean.fq.gz and 

E745-1.L500_SZAXPI015146-56_2_clean.fq.gz

Create soft links to my folder: 
/home/sebase/Genome-Analysis/data/raw_data/genomic/illumina

With:

[sebase@rackham3 illumina]$ ln -s /proj/uppmax2025-3-3/Genome_Analysis/1_Zhang_2017/genomics_data/Illumina/E745-1.L500_SZAXPI015146-56_1_clean.fq.gz /home/sebase/Genome-Analysis/data/raw_data/genomic/illumina/E745-1_1.fq.gz

[sebase@rackham3 illumina]$ ln -s /proj/uppmax2025-3-3/Genome_Analysis/1_Zhang_2017/genomics_data/Illumina/E745-1.L500_SZAXPI015146-56_2_clean.fq.gz /home/sebase/Genome-Analysis/data/raw_data/genomic/illumina/E745-1_2.fq.gz

Shortening their names to E735-1_x.fq.gz

