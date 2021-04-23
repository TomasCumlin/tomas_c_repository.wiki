**Instructions:**

A section for each analysis you run with explanations on
* methods you are using
* the results you got
* a short discussion


***


### Quality check - FastQC

# The method

After obtaining the RNA and DNA data, the first step was to analyse the quality of the data. The recommended program was FastQC. It is easy-to-use with no particular parameters needed. The output was a report for each sample with various quality values presented. 

The most interesting output was the phred scores all bases. A high score means that there is a high probability that the base was correctly assigned. FastQC suggests that the minimum threshold of an acceptable quality score is 20. 

# The results

All DNA samples showed quality scores greater than 28. An example of one of the samples are shown below.

![](https://github.com/TomasCumlin/tomas_c_repository/blob/main/analysis/quality_check/SRR4342129_1_paired_trimmed.png )


All RNA samples showed poor quality scores with many bases having a score lower than 20 towards the ends. An example of one of the samples are shown below.

![](https://github.com/TomasCumlin/tomas_c_repository/blob/main/analysis/quality_check/SRR4342137_2_untrimmed.png)


After trimming the RNA reads using trimmomatic, all bases with quality score below 20 was removed. 

![](https://github.com/TomasCumlin/tomas_c_repository/blob/main/analysis/quality_check/forward_paired_137_1_trimmed.png) 


# Short discussion

Since all phred scores were greater than 28 in the DNA sequences, no actions of pre-processing was pursued. 
The RNA samples all showed quality scores lower than 20, which meant that trimming was necessary.

***

### Trimming RNA data - Trimmomatic



***
### Metagenomic assembly - Megahit