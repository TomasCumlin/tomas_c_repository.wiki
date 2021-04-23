**Instructions:**

Any general thoughts, discussions, speculation, etc that you may have about the project and your overall results.

# Reads quality control

### What is the structure of a FASTQ file?
There are 4 lines in the FASRQ file for each entry: 
1. Sequence identifier: Information about the sequencing run and the cluster. 
2. The actual sequence
3. The + is a seperator
4. Phred-scores where ASCII character is used for each base to represent the quality at that position. 

### How is the quality of the data stored in the FASTQ files? How are paired reads identified?
The quality is stored at the fourth line, where the ASCII character represents the phred-score of the base at the second line. 

The paired reads are identified through the first line where the sequence identifier is. The name will either end with /1 or /2 depending on which end the read originates from. 

### How is the quality of your data?

**The DNA data (already trimmed)**

![](https://github.com/TomasCumlin/tomas_c_repository/blob/main/analysis/quality_check/SRR4342129_1_paired_trimmed.png)

![](https://github.com/TomasCumlin/tomas_c_repository/blob/main/analysis/quality_check/SRR4342129_2_paired_trimmed.png)

![](https://github.com/TomasCumlin/tomas_c_repository/blob/main/analysis/quality_check/SRR4342133_1_paired_trimmed.png)

![](https://github.com/TomasCumlin/tomas_c_repository/blob/main/analysis/quality_check/SRR4342133_2_paired_trimmed.png)

When observing the per base quality, it is seen that all reads have quality score greater than 28, which is considered good quality.

![](https://github.com/TomasCumlin/tomas_c_repository/blob/main/analysis/quality_check/SRR4342129_1_GC_content.png)

The GC count per read does not follow the expected distribution.

**The RNA data (untrimmed)** 

![](https://github.com/TomasCumlin/tomas_c_repository/blob/main/analysis/quality_check/SRR4342139_1_untrimmed.png)

All RNA data samples show low quality scores with one example presented here. For that reason, the RNA sequence data need to be trimmed. 



**The RNA data (trimmed)** 

![](https://github.com/TomasCumlin/tomas_c_repository/blob/main/analysis/quality_check/forward_paired_139_1_trimmed.png)

The trimming shows an improvement of the quality score where they are all over 20 now. The black whisker (which mark the 10th and 90th percentile), goes below 20 for the reverse unpaired reads. 

### What can generate the issues you observe in your data? Can these cause any problems during subsequent analyses?

GC content not following the expected distribution could be due to contaminants in the library. In this case, it is more likely that it is because there are several organisms that have different GC-content. 

The poor quality scores occur at the end of the bases in the RNA data, which could be due to adapter read-through.

# Reads preprocessing

### How many reads have been discarded after trimming?

For sample SRR4342137 it is around 18.3% (238118) of the length that's been discarded.
(initial length: 1304686 | Paired read length: 834308 | Forward read length: 226067 | Reverse read length: 6193)

For sample SRR4342139 it is around 26% (1213040) of the length that's been discarded.
(initial length: 1213040 | Paired read length: 700394| Forward read length: 192292 | Reverse read length: 4582)


### How can this affect your future analyses and results?
Since the quality of the data is now higher, the mapping is likely to be improved. 

### How is the quality of your data after trimming?

After trimming, all phread scores are over 20.

### What do the LEADING, TRAILING and SLIDINGWINDOW options do?
Leading removes bases from the beginning if a base's quality-score is below a certain threshold.

Trailing  removes bases from the end if a base's quality-score is below a certain threshold.

Sliding Windows mean that the trimming will take the average within the sliding window, and if the average quality-score is below a certain threshold, the segment within the sliding window is clipped. It starts scanning at the 5' end. 

# Genome and Metagenome Assembly

### What information can you get from the plots and reports given by the assembler (if you get any)?
There are no plots or reports. 

### What intermediate steps generate informative output about the assembly?

kX.contigs.fa has the contigs assembled from the de Bruijn graph. X stands for the order. 

kX.addi.fa is the contigs assembled after iteratively removing local low coverage unitigs in the de Bruijn graph, where X is the order. 

kK.local.fa contains the locally assembled contigs for k=K. 

kK.final.contigs.fa contains the stand-alone contigs for k=K; if local assembly is turned on, the file will be empty

### How many contigs do you expect? How many do you obtain?

### What is the difference between a ‘contig’ and a ‘unitig’?

A contig is a set of reads and together they represent a consensus of DNA. Meanwhile, a unitig is a type of contig where it is consistent with all the data including reads, overlaps, and mate. 

### What is the difference between a ‘contig’ and a ‘scaffold’?

While contigs are overlapping reads with gaps, scaffold is a set of contigs that connected through bridges. 

### What are the k-mers? What k-mer(s) should you use? What are the problems and benefits of choosing a small kmer? And a big k-mer?
### Some assemblers can include a read-correction step before doing the assembly. What is this step doing?
### How different do different assemblers perform for the same data?
### Can you see any other letter apart from AGTC in your assembly? If so, what are those?