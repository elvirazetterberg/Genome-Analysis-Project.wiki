# Measuring the read quality
* fastqc used
* analyze results before and after
* done on illumina only
* done before and after trimming

# Trimming adapters from Illumina reads
* trimmomatic
* sliding window, leading, trailing... etc what parameters were used and why.
* 4 outputs: forwards paired, forward unpaired, reverse paired, reverse unpaired: use which?? https://www.biostars.org/p/199938/. Seems that paired is what I want, and unpaired is for additional coverage. Paired: both reads from the PE reads survived the processing & trimming. Unpaired are reads where the partner was removed.