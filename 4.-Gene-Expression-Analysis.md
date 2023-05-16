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


# Deseq
- p < 0.001
- -1 < log2 fold change < 1 (fold change greater than 2 or smaller than 0.5, as said in the paper)
- get 1393 significant genes compared to 860 in the paper
- Analyzed GO terms for highest log2 fold change in expression between the human and BHI serums. 


Upregulated transport, nucleotide biosynthesis, 
Down regulated fatty acid biosynthesis (CoA) - doesn’t prioritize to store fat













































































































