# Long Read Assembly
## Method
The software Canu was used to assemble long reads to contigs. Both PacBio and Nanopore can be used for this, but I only used the PacBio reads. 

    canu -p $id -d $output genomeSize=3.2m -pacbio $read1 $read2 $read3 $read4 $read5 $read6

The genome size was estimated from [NCBI](https://www.ncbi.nlm.nih.gov/assembly/GCA_001750885.1?fbclid=IwAR25imSWLgB5BLU5hMbR4eHxffVdyhgzOEsJAwZyn6tZYbkAao_zZbbpnP8) to 3.2 Mb.

The complete code can be found in the following bash scripts:
* [loading](https://github.com/elvirazetterberg/Genome-Analysis-Project/blob/main/code/load_canu.sh)
* [running](https://github.com/elvirazetterberg/Genome-Analysis-Project/blob/main/code/run_canu.sh)

## Output analysis
The file efaecium.contigs.layout.tigInfo contained statistics on the coverage, 

sugRept = suggested repeat
sugBubb = suggested bubble
sucCirc = suggested circle??
numChildren = number of children


#tigID	tigLen	coverage	tigClass	sugRept	sugBubb	sugCirc	numChildren
1	2775643	38.08	contig	no	no	yes	12824
3	230627	25.32	contig	no	no	yes	711
4	17545	8.60	contig	no	no	no	23
5	40016	30.56	contig	no	no	yes	156
6	16055	9.88	contig	no	no	yes	22
7	16470	4.88	contig	no	no	yes	10
8	25090	7.91	contig	no	no	no	32
9	28215	14.00	contig	no	no	no	51
11	9787	2.21	contig	no	yes	no	4

## Quality Assessment
After assembly, the quality was assessed using quast (version 5.0.2) and a [reference genome](https://www.ncbi.nlm.nih.gov/data-hub/genome/?taxon=1352&reference_only=true) from ncbi. The reference is from a different strain, SRR24, and has a size of 2.9 Mb. It consists of one chromosome and one plasmid which are covered by a contig each. This should be kept in mind compared to our strain, which according to the paper on which this project is based contains one chromosome (around 2.8 Mb) and six plasmids. I therefore expect this reference to be good for the main chromosome and perhaps one plasmid, but I'm not sure how it will affect the other five plasmids.

Quast on the original contigs gave the following statistics:
- 9 contigs
- N50 = 2 775 643 which is the length of the shortest contig that covers half of the genome when laying contigs end-to-end from the longest one. 
- L50 = 1, meaning that it is the first contig laid out. This therefore seems to be a contig that represents the majority of the chromosome, also due to the size being similar to that of the reference. 
- HOWEVER, quast gives misassemblies and lots of stuff unaligned (mostly relocations, some translocations, one inversion. See image below.
- Misassemblies: 190, one contig, around 2.78 Mbp which is assumed to be the chromosome. The reference has a plasmid which seems to be correctly assembled.
- unaligned report: Seems to be the plasmids.
- Icarus: lots misassembled.
- Icarus: contig viewer: one correctly assembled but more than 50% unaligned.

From the [unaligned_report](https://github.com/elvirazetterberg/Genome-Analysis-Project/blob/main/results/quast_canu/contigs_reports/unaligned_report.txt)
(|1|2|3|
|:---:|:---:|:---:|
|4|5|6|)
Assembly                       efaecium.contigs
# fully unaligned contigs      3               
Fully unaligned length         58690           
# partially unaligned contigs  6               
Partially unaligned length     502919          
# N's                          0           

<img width="403" alt="image" src="https://user-images.githubusercontent.com/92426357/232047601-5d9b765e-b6fb-4abf-8e66-311e526ac3e1.png">

*Figure 1. Misassemblies plot from original assembly.*


Assembly                     efaecium.contigs
fully unaligned contigs      3               
Fully unaligned length       58690           
partially unaligned contigs  6               
Partially unaligned length   502919          
N's                          0               


The quast bash scripts can be found here:
* [loading](https://github.com/elvirazetterberg/Genome-Analysis-Project/blob/main/code/load_quast.sh)
* [running](https://github.com/elvirazetterberg/Genome-Analysis-Project/blob/main/code/run_quast.sh)

## Polishing the Long Read Assembly

Pilon 1.24 was used to combine the illumina short reads with the long read PacBio assembly to polish it. Bwa (version 0.7.17) was used along with samtools (version 1.17) to prepare for pilon by mapping the illumina reads to the contigs, and then doing a file conversion. Finally, pilon was used to polish the contigs using the reads and return a corrected assembly.

The code line to run pilon is below.

    java -jar $PILON_HOME/pilon.jar --genome $contigs --frags $bwasortbam

The flag --frags was used since it specifies that the reads are paired end, which ours are.

The complete code can be found in the following scripts:
* [loading](https://github.com/elvirazetterberg/Genome-Analysis-Project/blob/main/code/load_pilon.sh)
* [running](https://github.com/elvirazetterberg/Genome-Analysis-Project/blob/main/code/run_pilon.sh)

## Quality Assessment After Polishing
Again, quast was run to analyze the polished assembly. The same base code was used for quast, but a different job submitted. The results are analyzed below.

* [slurm job](https://github.com/elvirazetterberg/Genome-Analysis-Project/blob/main/code/job_quast_pilon.sh)

BLA BLA BLA


***


# Short Read Assembly
## Method
https://github.com/ablab/spades/blob/spades_3.15.5/README.md

Spades was run to create an assembly using illumina and nanopore reads. The --careful option was used to reduce mismatches and short indels. 

    spades.py -1 $read1illumina -2 $read2illumina --nanopore $nanoreads -o $output --careful --tmp-dir $SNIC_TMP

The full code can be found via the following links:
* [loading](https://github.com/elvirazetterberg/Genome-Analysis-Project/blob/main/code/load_spades.sh)
* [running](https://github.com/elvirazetterberg/Genome-Analysis-Project/blob/main/code/run_spades.sh)

## Quality Assessment
The quality was evaluated using quast again.

- why the same misassemblies plots from quast but diff mummer?
- spades mummer better
- spades more contigs (less contiguous)
- spades from quast report less of genome
- pilon (after canu): seems to be an inversion of our bacterial genome
- visualize blast

The job to run quast on the spades assembly can be found via the following link:
* [slurm job](https://github.com/elvirazetterberg/Genome-Analysis-Project/blob/main/code/run_quast_spades.sh)


***


# Synteny Comparison
mummerplot -- maybe improve using flags. Comments in the run script
blast.
artemis act
- nothing maps to the plasmid in the artemis act plot
- flipped compared to mummerplot. look at the smaller inverted region.

Code:
* [loading](https://github.com/elvirazetterberg/Genome-Analysis-Project/blob/main/code/load_mummer.sh)
* [running](https://github.com/elvirazetterberg/Genome-Analysis-Project/blob/main/code/run_mummer.sh)

***


# Choosing the Best Assembly
The long read assembly created using PacBio reads and the canu assembler, polished with Illumina short reads, was chosen as the best assembly. It had the fewest contigs, making it more reliable in term of ... 

# Structural and Functional Annotation
The software Prokka was used for structural and functional annotation. After loading, it was run using the following line:

    prokka --outdir $out --prefix annotated_genome --genus Enterococcus --species faecium --strain E745 $contigs

Where out and contigs are variables containing paths to the output directory and polished canu assembly, respectively.

The complete code can be found in the following bash scripts:
* [loading](https://github.com/elvirazetterberg/Genome-Analysis-Project/blob/main/code/load_prokka.sh)
* [running](https://github.com/elvirazetterberg/Genome-Analysis-Project/blob/main/code/run_prokka.sh)

- visualize with artemis


