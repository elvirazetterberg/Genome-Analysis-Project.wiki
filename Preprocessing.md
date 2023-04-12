# Script
The following results were produced by sending [jobqual.sh](https://github.com/elvirazetterberg/Genome-Analysis-Project/blob/main/code/jobqual.sh) as an sbatch job to slurm. This bash script simply runs [quality_trim.sh](https://github.com/elvirazetterberg/Genome-Analysis-Project/blob/main/code/quality_trim.sh). All required modules are in the script [prepro_load.sh](https://github.com/elvirazetterberg/Genome-Analysis-Project/blob/main/code/prepro_load.sh), which is the first thing to run in quality_trim. The code and its parameters are discussed further in the method section, below.

# Method
The tool fastqc was used to measure the quality of the Illumina reads before and after trimming the adapters from the ends. This takes input files of reads, in this paired-end reads, and outputs html files of the read quality. Two graphs were returned. Only the illumina reads were analyzed (WHY???), in order to see how trimming the adapters affects the quality.


    code


# Results
## Measuring the read quality
The tool fastqc was used to measure the quality of the Illumina reads before and after trimming the adapters from the ends. The results as a graph with quality over read position are included below.

* analyze results before and after


# Trimming adapters from Illumina reads
* trimmomatic
* sliding window, leading, trailing... etc what parameters were used and why.
* 4 outputs: forwards paired, forward unpaired, reverse paired, reverse unpaired: use which?? https://www.biostars.org/p/199938/. Seems that paired is what I want, and unpaired is for additional coverage. Paired: both reads from the PE reads survived the processing & trimming. Unpaired are reads where the partner was removed.
* adapter: TruSeq3-PE-2.fa. https://www.biostars.org/p/478810/