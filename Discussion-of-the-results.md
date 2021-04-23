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

The GC count per read does not follow the expected distribution and could be due to contaminants in the library.

What can generate the issues you observe in your data? Can these cause any
Problems during subsequent analyses?

