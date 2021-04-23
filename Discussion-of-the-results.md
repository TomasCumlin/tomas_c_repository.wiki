# 1. Reads quality control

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

