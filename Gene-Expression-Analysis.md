RNASeq
- map to genome using bwa


Count mapping (how many mRNA reads are mapped to each gene in the genome, for BHI medium vs Serum?)
- -m union: recommmended mode
- nonunique: default none
- -f bam: bam format
- -r pos: the alignment is sorted by position. This is the default using samtools sort.
- -t cds: coding sequence. We have no exons in a bacterium.
- -i gene_id: use gene ID as identification for the counts.
    htseq-count -m union --nonunique none -f bam -r pos -t cds -i gene_id -c ${rnaseq}_count.csv $file $genome


Visualize counts using DESeq2
- using Rstudio though terminal
