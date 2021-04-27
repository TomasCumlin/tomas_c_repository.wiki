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

CheckM is a suitable tool for evaluation of metagenomic data. It gives basic statistics of the bins, estimates the completeness and contamination, and gives an approximated taxonomic ID. The input is the fasta-files, obtained from the binning step and the output is various files, including report with various statistics.

Since the bin files can't contain any dots in their file-names, the following command was used to replace the dots with a dash:

$ mmv '*.*' '#1_#2'

### Results
### Short Discussion