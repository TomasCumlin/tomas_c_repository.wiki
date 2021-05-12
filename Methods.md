**Instructions:**

A section for each analysis you run with explanations on
* methods you are using
* the results you got
* a short discussion


***


# Quality check - FastQC

### The method

After obtaining the RNA and DNA data, the first step was to analyse the quality of the data to see that the probability is high that a certain base was correctly assigned from the sequencing process. The recommended program was FastQC. It is easy-to-use and is suitable for short reads and no particular parameters need to be specified. The output is a report for each sample with various quality values presented. Some examples are per base gc content and sequence length distribution.

The major output that I focused on was the phred scores of all bases. A high score means that there is a high probability that the base was correctly assigned. FastQC suggests that the minimum threshold of an acceptable quality score is 20. 

### The results

All DNA samples showed quality scores greater than 28 which FastQC has classified as the top range of quality scores (the green field). An example of one of the DNA samples are shown below.

![](https://github.com/TomasCumlin/tomas_c_repository/blob/main/analysis/quality_check/SRR4342129_1_paired_trimmed.png )


All RNA samples showed some poor quality scores with many bases having a score lower than 20 towards the ends. An example of one of the RNA samples are shown below.

![](https://github.com/TomasCumlin/tomas_c_repository/blob/main/analysis/quality_check/SRR4342137_2_untrimmed.png)


After trimming the RNA reads using trimmomatic, all bases with quality score below 20 were removed. The example below is the same sample from above, but after trimming it.

![](https://github.com/TomasCumlin/tomas_c_repository/blob/main/analysis/quality_check/reverse_paired_137_2_trimmed.png)


### Short discussion

Since all phred scores were greater than 28 in the DNA sequences, it was concluded that those sample did not need any pre-processing before the assembly step.
 
The RNA samples all showed quality scores lower than 20, which meant that trimming was necessary, followed by performing another quality check.

***

# Trimming RNA data - Trimmomatic


### The Method

The results from the quality check showed that trimming had to be done on the RNA data, in order to get rid of low quality data and adapters. The recommended program was trimmomatic. Trimmomatic can trim and crop sequence data. There are two modes. The first mode is the paired end mode which maintain correspondence of read pairs and tries to find adapter or PCR primer fragments though information from the paired reads. The second mode is the single end mode. Due to lack of experience with this method, the initial attempt was to have the settings for the leading, trailing and sliding windows to be the same as the example from the trimmomatic manual.

Leading: 3

Trailing: 3

Sliding Windows: 4:15


### The Results

Sample SRR4342137 was shortened around 18.3 %

Sample SRR4342139 was shortened around 26 %


### Short discussion 

As expected, some reads were trimmed. As mentioned in the quality check part, the trimming helped removing bases where the quality score was lower than 20. It was concluded that the RNA data was not fit for the mapping step.

***
# Metagenomic assembly - Megahit

### The method

Megahit is a de novo sequence assembler that is optimized for metagenomes by using de Bruijn graph. The output is all the contigs in a fasta-file.  

In the original paper (paper 4), they used a different assembler, but the same settings for the different parameter were used.


kmin-1pass:  This is a memory efficient setting if data has low depth, which is common for metagenomics data collected from soil.

k-min 65:    This is the minimum size of a kmer for the assembly (and must be an odd number).

k-max 105:   This is the maximum size of a kmer for the assembly (must be an odd number).

k-step 10:   This is the size of kmer incriment for each iteration. A low value is more friendly to data with low coverage.


### The Results

The result is a fasta-file that contains all contigs, 346474 contigs in total and they all contain A, C, G or T letters. There is also data saved from the intermediate steps of the assembly process. 


### Short discussion

Evaluation of the assembly will be done in the next step: using the software metaquast. 


***

# Assembly evaluation - Metaquast

### The method

Quast evaluates genome assemblies by computing various metrics, and Metaquast is specifically for metagenomic data since it can use multiple files (and references if wanted).

The input file is the obtained fasta-file from the assembly step using megahit, since it is the assembly we want to evaluate.

The most important output is a report that summarises the amount of contigs of certain lengths, lengths of contigs, N50 among others.   


### The results

|Genome statistics |	final.contigs |
| --- | --- |
|Genome fraction (%)| 	13.367|
|Duplication ratio |	1.032|
|Largest alignment |	4519|
|Total aligned length |	349658|


|Statistics without reference| |
| --- | --- |	
|# contigs| 	190394|
|# contigs (>= 0 bp)|	346474|
|# contigs (>= 1000 bp)|	61509|
|# contigs (>= 5000 bp)|	3941|
|# contigs (>= 10000 bp)|	1100|
|# contigs (>= 25000 bp)|	204|
|# contigs (>= 50000 bp)|	55|
|Largest contig|	266140|
|Total length|	231303815|
|Total length (>= 0 bp)|	291644663|
|Total length (>= 1000 bp)|	143821520|
|Total length (>= 5000 bp)|	41599652|
|Total length (>= 10000 bp)|	22518783|
|Total length (>= 25000 bp)|	9767207|
|Total length (>= 50000 bp)|	4757023|
|N50|	1358|
|N75|	764|
|L50|	37128|
|L75|	95711|

### Short Discussion

It is seen that the number of contigs longer than 50kpb, are fewer compared to the original paper since I am working with a smaller subset of the original data. I also only obtained one reference species while I was expecting several. Since there will be a phylogeny assignment, this is something that can be overlooked at this step.

***

# Binning - Metabat

### The Method

Metabat performs the binning of the metagenomic data by using empirical probabilistic distances of genome abundance and tetranucleotide frequency. The output is genome bins obtained from the assembly.

The following command was used to obtain number of contigs for each bin.

grep -c ">" "name of fasta-file" 


### The results

27 bins were obtained (as fasta files). 

|File|# contigs|
| --- | --- |	
|binning.1.fa|962|
|binning.2.fa|221|
|binning.3.fa|217|
|binning.4.fa|406|
|binning.5.fa|37|
|binning.6.fa|304|
|binning.7.fa|686|
|binning.8.fa|341|
|binning.9.fa|149|
|binning.10.fa|549|
|binning.11.fa|196|
|binning.12.fa|416|
|binning.13.fa|3256|
|binning.14.fa|387|
|binning.15.fa|827|
|binning.16.fa|341|
|binning.17.fa|371|
|binning.18.fa|66|
|binning.19.fa|161|
|binning.20.fa|267|
|binning.21.fa|329|
|binning.22.fa|307|
|binning.23.fa|388|
|binning.24.fa|436|
|binning.25.fa|292|
|binning.26.fa|52|
|binning.27.fa|100|

### Short Discussion

The original paper obtained 76 bins, while I obtained 27, which is expected since I am working with a subset. When comparing number of contigs in bins and contigs larger than 2.5 kbp in my assembly, it seems that the procedure went as expected.


***

# Binning Evaluation - CheckM

### The Method

CheckM is a suitable tool for evaluation of metagenomic data. It gives basic statistics of the bins, estimates the completeness and contamination, and gives an approximated taxonomic ID. The input is the fasta-files, obtained from the binning step and the output is various files, including report with various statistics. In this case, I am mostly interested in completeness of bins and contamination, since these are important factors when it comes to assigning the correct taxonomic ID of my genomes and also do the mapping. A table that includes the contamination and completeness of the bins are presented in the obtained slurm-file after running the batch work. 

Since the bin files can't contain any dots in their file-names, the following command was used to replace the dots with a dash:

$ mmv '*.*' '#1_#2'

### Results

| Bin Id     | Marker lineage                   | # genomes | # markers | # marker sets | 0   | 1   | 2  | 3  | 4  | 5+ | Completeness | Contamination | Strain heterogeneity |
|------------|----------------------------------|-----------|-----------|---------------|-----|-----|----|----|----|----|--------------|---------------|----------------------|
| binning_13 | root (UID1)                      | 5656      | 56        | 24            | 0   | 0   | 0  | 0  | 1  | 55 | 100.00       | 761.00        | 3.53                 |
| binning_26 | c__Gammaproteobacteria (UID4274) | 112       | 577       | 287           | 25  | 541 | 8  | 3  | 0  | 0  | 98.48        | 3.64          | 17.65                |
| binning_1  | k__Bacteria (UID203)             | 5449      | 104       | 58            | 1   | 11  | 30 | 48 | 13 | 1  | 98.28        | 144.73        | 48.85                |
| binning_11 | k__Bacteria (UID2565)            | 2921      | 142       | 87            | 3   | 139 | 0  | 0  | 0  | 0  | 97.63        | 0.00          | 0.00                 |
| binning_2  | k__Bacteria (UID1453)            | 901       | 171       | 117           | 10  | 150 | 11 | 0  | 0  | 0  | 92.31        | 4.42          | 27.27                |
| binning_25 | k__Bacteria (UID3187)            | 2258      | 188       | 117           | 19  | 165 | 4  | 0  | 0  | 0  | 86.22        | 2.56          | 25.00                |
| binning_12 | k__Bacteria (UID203)             | 5449      | 104       | 58            | 9   | 59  | 33 | 3  | 0  | 0  | 86.21        | 29.00         | 7.14                 |
| binning_7  | k__Archaea (UID2)                | 207       | 145       | 103           | 18  | 27  | 38 | 36 | 18 | 8  | 84.95        | 136.76        | 44.79                |
| binning_10 | k__Bacteria (UID203)             | 5449      | 104       | 58            | 11  | 55  | 38 | 0  | 0  | 0  | 84.33        | 35.90         | 28.95                |
| binning_5  | k__Bacteria (UID2495)            | 2993      | 147       | 91            | 21  | 126 | 0  | 0  | 0  | 0  | 81.32        | 0.00          | 0.00                 |
| binning_16 | k__Bacteria (UID2495)            | 2993      | 147       | 91            | 35  | 111 | 1  | 0  | 0  | 0  | 77.63        | 0.10          | 0.00                 |
| binning_24 | k__Archaea (UID2)                | 207       | 149       | 107           | 33  | 61  | 47 | 8  | 0  | 0  | 74.61        | 39.75         | 52.11                |
| binning_20 | p__Actinobacteria (UID1454)      | 732       | 199       | 116           | 50  | 143 | 6  | 0  | 0  | 0  | 73.35        | 2.52          | 66.67                |
| binning_14 | f__Rhodobacteraceae (UID3340)    | 84        | 568       | 330           | 154 | 400 | 14 | 0  | 0  | 0  | 69.73        | 2.32          | 78.57                |
| binning_15 | k__Bacteria (UID2565)            | 2921      | 142       | 87            | 39  | 64  | 35 | 3  | 1  | 0  | 69.65        | 28.26         | 72.00                |
| binning_18 | p__Euryarchaeota (UID3)          | 148       | 188       | 125           | 46  | 142 | 0  | 0  | 0  | 0  | 69.20        | 0.00          | 0.00                 |
| binning_3  | k__Bacteria (UID2495)            | 2993      | 147       | 91            | 35  | 110 | 2  | 0  | 0  | 0  | 68.93        | 2.20          | 50.00                |
| binning_8  | k__Bacteria (UID1453)            | 901       | 171       | 117           | 48  | 121 | 2  | 0  | 0  | 0  | 67.44        | 0.71          | 0.00                 |
| binning_23 | o__Actinomycetales (UID1663)     | 488       | 310       | 185           | 105 | 199 | 6  | 0  | 0  | 0  | 65.39        | 1.35          | 16.67                |
| binning_17 | c__Gammaproteobacteria (UID4267) | 119       | 544       | 284           | 236 | 305 | 3  | 0  | 0  | 0  | 58.21        | 0.62          | 100.00               |
| binning_4  | k__Bacteria (UID203)             | 5449      | 104       | 58            | 71  | 33  | 0  | 0  | 0  | 0  | 44.44        | 0.00          | 0.00                 |
| binning_22 | k__Bacteria (UID1453)            | 901       | 171       | 117           | 88  | 79  | 4  | 0  | 0  | 0  | 39.75        | 3.42          | 75.00                |
| binning_21 | k__Bacteria (UID203)             | 5449      | 104       | 58            | 78  | 21  | 4  | 1  | 0  | 0  | 37.93        | 10.34         | 57.14                |
| binning_19 | p__Cyanobacteria (UID2143)       | 129       | 472       | 368           | 313 | 158 | 1  | 0  | 0  | 0  | 33.90        | 0.27          | 0.00                 |
| binning_6  | k__Bacteria (UID2565)            | 2921      | 140       | 85            | 108 | 31  | 1  | 0  | 0  | 0  | 19.93        | 1.18          | 0.00                 |
| binning_9  | p__Euryarchaeota (UID3)          | 148       | 188       | 125           | 154 | 34  | 0  | 0  | 0  | 0  | 15.77        | 0.00          | 0.00                 |
| binning_27 | k__Bacteria (UID203)             | 5449      | 102       | 56            | 99  | 3   | 0  | 0  | 0  | 0  | 3.57         | 0.00          | 0.00                 |

### Short Discussion

From these results, it was concluded to use bins with completeness greater than 61 % and contamination lower than 6 %, thresholds obtained from the original paper, as those were the limits used for their selected bins. 


*** 

# Annotation - Prokka

### The method


Prokka provides structural and functional annotation of the genomes from the binning. Besides adding in input files (the bins fasta-files) and output directory in the script for prokka, some other parameters are specified. The binning evaluation using checkM gave the information if the bin is of the bacteria or archaea domain, which is specified in the annotation mode in order to improve the annotation (bacteria is default so this parameter can be left out for those bins). Another parameter to specify is that the data is metagenomic data. Adding "-- prefix .." tells the software what name the output folder should have for that specific bin. 

The output is a set of files for each bin. A txt file gives the number of contigs, bases, CDS, rRNA, tRNA and tmRNA. A faa-file is the protein fasta file. The number of hypothetical proteins are obtained using this command:

grep -c "hypothetical protein" <fasta file>


### The Results

|Bin|Kingdom|Contigs|bases|CDS|rRNA|tRNA|tmRNA|Hypothetical proteins| 
| --- | --- | --- | --- | --- | --- | --- | --- | --- | 
|Bin 2|Bacteria|221|1904290|1840|4|31|1|695|
|Bin 3|Bacteria|217|1400368|1302|n/a|25|1|616|
|Bin 5|Bacteria|37|1604975|1432|1|35|1|668|
|Bin 8|Bacteria|341|1634917|1566|n/a|29|n/a|648|
|Bin 11|Bacteria|196|3554206|2780|1|52|1|1552|
|Bin 12|Bacteria|416|2821187|2792|1|45|n/a|1332|
|Bin 15|Bacteria|827|4156996|3638|1|71|n/a|2316|
|Bin 16|Bacteria|341|2122041|1941|1|29|n/a|1079|
|Bin 18|Archaea|66|1384100|1169|1|39|n/a|699|
|Bin 20|Bacteria|267|1287121|1376|n/a|32|n/a|695|
|Bin 23|Bacteria|388|1985380|1989|n/a|51|1|1086|
|Bin 25|Bacteria|292|2675843|2450|n/a|33|n/a|1167|
|Bin 26|Bacteria|52|2568295|2511|1|39|1|975|

### Short Discussion 

The results show that prokka detected several protein-coding regions in the bins but struggled to annotate many, since these genomes are from less studied species. 


***

# Mapping - BWA  &   Post-mapping analyses - Samtools

### The method

BWA is used to map sequences against a reference sequence. In this case, the reference genomes are my bins and the sequences that I map are my trimmed RNA data. This means that code must be written for all 13 bins. The output is a sam-file.

In order to decrease file-size and make analysis easier, the sam-files are converted bam-files and with data sorted.

To extract the relevant information from the bam-files, samtools' flagstat was used with the following command:

$ samtools flagstat bin_X_3X_sorted.bam

### The results

### Short Discussion

***

# Read counting - HTSeq

### The method

Due to issues with iterating integers, instead of making a for loop going through single numbers, a list will all the bin names were created, i.e. "bin_x". Since the bins from the binning step using metabat, had the names "binning_x", their names were changed to "bin_x" so the iteration could use the same names for all directories.

The ouput is the out-files which contain a list of gene-IDs (but not the names of them) and their abundance. In order to obtain the name of the most expressed genes for each bin, the following procedure was followed.

* The out-files were sorted using: $sort -k 2n <file name>
* The three most expressed genes were selected. 
* The IDs of these genes were searched for in the gff-file using: $grep <"gene ID"> <file name of the bin>
* Then the gene name could be searched for in ncbi to obtain information about its function.

### The results

### Bin 2
          
|                 | **SRR4342137**           |        | **SRR4342139**          |        |
|-----------------|----------------------|--------|----------------------|--------|
| Expression rank | Gene name            | Counts | Gene name            | Counts |
|               1 | hypothetical protein |   1092 | hypothetical protein |    480 |
|               2 | hypothetical protein |    468 | pheT                 |     81 |
|               3 | hypothetical protein |    224 | ybeY                 |     36 |


### Bin 2

|                 | SRR4342137           |        | SRR4342139           |        |
|-----------------|----------------------|--------|----------------------|--------|
| Expression rank | Gene name            | Counts | Gene name            | Counts |
|               1 | hypothetical protein |    101 | hypothetical protein |    384 |
|               2 | dnaK                 |     68 | dnaK                 |    105 |
|               3 | lon2                 |     56 | rpmI                 |     63 |

### Bin 5

|                 | SRR4342137           |        | SRR4342139           |        |
|-----------------|----------------------|--------|----------------------|--------|
| Expression rank | Gene name            | Counts | Gene name            | Counts |
|               1 | radA                 |   3189 | rpsS                 |    105 |
|               2 | rpsS                 |    141 | hypothetical protein |     96 |
|               3 | hypothetical protein |     97 | dnaK                 |     46 |

### Bin 8

|                 | SRR4342137 |        | SRR4342139 |        |
|-----------------|------------|--------|------------|--------|
| Expression rank | Gene name  | Counts | Gene name  | Counts |
|               1 | tuf_2      |     25 | tuf_2      |     12 |
|               2 | groL1      |     14 | atpA       |      6 |
|               3 | rpoB       |     12 | rlmB       |      6 |

### Bin 11

|                 | SRR4342137           |        | SRR4342139           |        |
|-----------------|----------------------|--------|----------------------|--------|
| Expression rank | Gene name            | Counts | Gene name            | Counts |
|               1 | hypothetical protein |    610 | hypothetical protein |    261 |
|               2 | tuf                  |     10 | groL1_2              |     15 |
|               3 | groL1_2              |      9 | hypothetical protein |     11 |

### Bin 12

|                 | SRR4342137           |        | SRR4342139           |        |
|-----------------|----------------------|--------|----------------------|--------|
| Expression rank | Gene name            | Counts | Gene name            | Counts |
|               1 | hypothetical protein |     33 | hypothetical protein |     60 |
|               2 | hypothetical protein |     27 | hypothetical protein |     43 |
|               3 | tuf                  |     15 | fusA                 |     31 |

### Bin 15

|                 | SRR4342137           |        | SRR4342139           |        |
|-----------------|----------------------|--------|----------------------|--------|
| Expression rank | Gene name            | Counts | Gene name            | Counts |
|               1 | hypothetical protein |     49 | hypothetical protein |     31 |
|               2 | hypothetical protein |     25 | hypothetical protein |     19 |
|               3 | hypothetical protein |     18 | hypothetical protein |     14 |

### Bin 16

|                 | SRR4342137           |        | SRR4342139           |        |
|-----------------|----------------------|--------|----------------------|--------|
| Expression rank | Gene name            | Counts | Gene name            | Counts |
|               1 | hypothetical protein |    418 | pnp_1                |    111 |
|               2 | pnp_1                |     94 | hypothetical protein |     88 |
|               3 | rpoC                 |     10 | hypothetical protein |     37 |

### Bin 18

|                 | SRR4342137           |        | SRR4342139           |        |
|-----------------|----------------------|--------|----------------------|--------|
| Expression rank | Gene name            | Counts | Gene name            | Counts |
|               1 | hypothetical protein |    474 | hypothetical protein |    161 |
|               2 | hypothetical protein |    187 | tuf_2                |     81 |
|               3 | dnaK                 |     66 | dnaK                 |     66 |

### Bin 20

|                 | SRR4342137           |        | SRR4342139 |        |
|-----------------|----------------------|--------|------------|--------|
| Expression rank | Gene name            | Counts | Gene name  | Counts |
|               1 | tufA                 |     24 | tufA       |     31 |
|               2 | hypothetical protein |     19 | groL1      |     18 |
|               3 | fusA                 |     10 | fabG_1     |     16 |

### Bin 23

|                 | SRR4342137           |        | SRR4342139           |        |
|-----------------|----------------------|--------|----------------------|--------|
| Expression rank | Gene name            | Counts | Gene name            | Counts |
|               1 | hypothetical protein |    732 | hypothetical protein |    972 |
|               2 | tuf                  |     25 | topA                 |     90 |
|               3 | fusA                 |     14 | hypothetical protein |     35 |

### Bin 25

|                 | SRR4342137           |        | SRR4342139           |        |
|-----------------|----------------------|--------|----------------------|--------|
| Expression rank | Gene name            | Counts | Gene name            | Counts |
|               1 | hypothetical protein |    234 | hypothetical protein |    108 |
|               2 | hypothetical protein |     64 | hypothetical protein |     98 |
|               3 | speE_6               |     29 | icd_2                |     96 |

### Bin 26

|                 | SRR4342137 |        | SRR4342139 |        |
|-----------------|------------|--------|------------|--------|
| Expression rank | Gene name  | Counts | Gene name  | Counts |
|               1 | groL       |     43 | fliC       |    109 |
|               2 | dacC       |     33 | takP       |     63 |
|               3 | fusA       |      9 | groL       |     50 |

### Short Discussion

# Phylogenetic placement - Phylophlan

### The Method

Phylophlan is used to reconstruct a phylogenetic tree out of these genomes. By doing this, it is possible to see how the species relate to each other in an evolutionary context. The genomes will have a shared core genome, and from there, it can be possible to estimate how closely related the species are and help to classify them. 

In this case, the PhyloPhlAn 3.0 script (phylophlan.py), already available at Uppmax, is used and no installation of the software has to be made. Because of this, some changes from the student manual are made in terms of which modules are loaded. Phylophlan is loaded, and an older version of python (2.7.11). Biopython is not loaded.

From the phylophlan software environment in Uppmax, soft links are created in one’s personal folder at Uppmax. In order for the script to work, that folder structure has to be the same as the folder structure in the phylophlan environment on Uppmax.

One folder in the personal workspace is named “metagenome”, which is the title of this project. In that folder, the bins obtained from metabat and further selected through checkM, are placed. These bins are the input in the phylophlan script command.  

The output is a phylogenetic tree which contains several species, and the bins placed among them, pending on which they are the most closely related to. The tree file is visualized in itol as  a circular tree, since there are so many species included. At this webpage, it is possible to search for the bins and where they are located in the tree, and then see the id of the species most closely related to them. Thereafter, this identification can be compared to the one provided by checkM to see if the results from the two softwares comply.

### Results


![](https://github.com/TomasCumlin/tomas_c_repository/blob/main/images/tree_circular.png)
_Figure x. The obtained tree-file visualised as a circular tree._

| Bin    | Closest related species          | Closest related identified species  | checkM's classification      |
|--------|----------------------------------|---------------------------------------|------------------------------|
| Bin 2  | Bin 2                            |     Acidimicrobium ferrooxidans, strain DSM 10331 (t644736322)       | Kingdom: Bacteria            |
| Bin 3  | Bin 5                            |     Chloroherpeton thalassium, strain 35110 (t642555123)         | Kingdom: Bacteria            |
| Bin 5  | Bin 3                            |     Chloroherpeton thalassium, strain 35110 (t642555123)           | Kingdom: Bacteria            |
| Bin 8  | Bin 8                            |     Acidimicrobium ferrooxidans, strain DSM 10331 (t644736322)       | Kingdom: Bacteria            |
| Bin 11 | Bin 15                           |     Blastopirellula marina, strain 3645 (t638341020)             | Kingdom: Bacteria            |
| Bin 12 | Bin 2, Bin 8                     |     Acidimicrobium ferrooxidans, strain DSM 10331 (t644736322)       | Kingdom: Bacteria            |
| Bin 15 | Bin 11                           |     Blastopirellula marina, strain 3645 (t638341020)              | Kingdom: Bacteria            |
| Bin 16 | Bin 3, Bin 5                     |     Chloroherpeton thalassium, strain 35110 (t642555123)           | Kingdom: Bacteria            |
| Bin 18 |     t646564534      |     Ferroglobus placidus, strain 10642 (t646564534)           | Phylum: Euryarchaeota        |
| Bin 20 |    t646311917        |     Conexibacter woesei, strain 14684 (t646311917)             | Phylum: Actinobacteria       |
| Bin 23 | t647533207           | Scardovia inopinata, strain F0304 (t647533207)                | Order: Actinomycetales       |
| Bin 25 |      t649633030    |     Candidatus Nitrospira Nitrospira, strain defluvii (t649633030)         | Kingdom: Bacteria            |
| Bin 26 |     t646564502       |     Allochromatium vinosum, strain DSM 180 (t646564502)            | Class:   Gammaproteobacteria |

_Table x. The species in which was the most closely related to the bins, and what checkM had classified each bin as._

### Short Discussion

When comparing each bin’s closest related species with its checkM classification, everything complies except for bin 23. Bin 23’s closest related species was Scardovia inopinata, which belongs to the order Bifidobacteriales. CheckM predicted bin 23 to belong to the order Actinomycetales. When observing the phylogenetic tree in iTOL, at rectangular format, it can be seen that bin 23 is not closely related to any species, which could explain why its closest neighbor in the tree is of another order. Considering that all other bins have complying results from phylophlan and checkM, it is likely that the results from checkM are reliable. 

It can be observed that some bins’ closest neighbor are another bin, which is reasonable since they derive from the same environment and similar species with similar properties will reside there.

