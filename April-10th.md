Im running Quast for both the spades (Nanopore+Illumina reads) and the pacbio reads. 

It worked, but the report only showerd graphs for pacbio. 

I realized my folder 02_genome_assembly had a misspelling, so i renamed it. Now there are files everywhere. Need to remember in the future

I redid quast for both of them in order to compare. 

The spades assembly looked very bad. I will try to do a new one on the untrimmed data as it already looked good. 

The untrimmed spades run is done. Still looks bad. 

I have started the prokka gene annotation step for the pacbio reads. But i decided to use MUMmerplot to further look at the quality of the pacbio genome. I will need to find a reference genome next. 

push: prokka job 