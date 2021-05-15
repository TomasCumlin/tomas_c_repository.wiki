**Instructions:**

Any general thoughts, discussions, speculation, etc that you may have about the project and your overall results.

# Reads quality control

### What is the structure of a FASTQ file?

The FASTQ file is text-based where there are 4 lines for each entry: 

1. Sequence identifier: It begins with an @ and gives the name of the sequence and optionally a description.  
2. The actual sequence in letters
3. The + is a separator
4. Phred-scores where ASCII character is used for each base to represent the quality at that position. 


### How is the quality of the data stored in the FASTQ files?

The quality is stored at the fourth line, where the ASCII character represents the quality-score of the base at the second line. 

### How are paired reads identified?

The paired reads are identified through the first line where the sequence identifier is. The name will either end with /1 or /2 depending on which mode the sequencing was performed at (paired end mode means the name will end with /1). 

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

The poor quality scores occur at the end of the bases in the RNA data, which is due to adapter read-through. The adapters are removed in the trimming process.


## General thoughts/Discussion

As mentioned in the questions, it can be seen that the DNA reads is of high quality and no pre-processing needs to be done before the assembly part, based on the obtained quality scores. The RNA data shows low quality scores, therefore pre-processing, in this case trimming, needs to be done to remove the adapters and low quality data. 

***

# Reads preprocessing

### How many reads have been discarded after trimming?

For sample SRR4342137 it is around 18.3 % (238118 bases) of the length that's been removed.
(initial length: 1304686 | Paired read length: 834308 | Forward read length: 226067 | Reverse read length: 6193)

For sample SRR4342139 it is around 26 % (1213040 bases) of the length that's been removed.
(initial length: 1213040 | Paired read length: 700394| Forward read length: 192292 | Reverse read length: 4582)


### How can this affect your future analyses and results?

Since the quality of the data is now higher and the adapters are removed, the mapping is likely to be improved. 

### How is the quality of your data after trimming?

After trimming, all phread scores are greater than 20.

### What do the LEADING, TRAILING and SLIDINGWINDOW options do?

Leading removes bases from start of the read if the quality-score is below a certain threshold.

Trailing  removes bases from the end of the read if the quality-score is below a certain threshold.

Sliding Windows mean that the trimming will take the average within the sliding window, and if the average quality-score is below a certain threshold, the segment within the sliding window is clipped. It starts scanning at the 5' end. 

## General thoughts/Discussion


Looking at the obtained data, it was calculated that the trimming did remove data from the RNA sequences. When performing the quality check on the trimmed RNA data, it could be seen that data with low quality scores had been removed, indicating that the adapters were removed and other potential low-quality data. Since the new quality scores were greater than 20, it was concluded that the trimmed data was fit for the mapping step.

***

# Genome and Metagenome Assembly

### What information can you get from the plots and reports given by the assembler (if you get any)?

There are no plots or reports. 

### What intermediate steps generate informative output about the assembly?

You get the contigs in fasta-files, kK.contigs.fa, that are assembled from de Brujin graph of order K. K ranges from 65-105, with a step of 10 in between, as specified in the settings.

kK.addi.fa files are assembled contigs but with local low coverage unitigs removed in the de Bruijn graph, of order K. 

kK.local.fa files are the locally assembled contig, where k=K. 

kK.final.contigs.fa files are supposed to contain the stand-alone contigs for k=K, but these files are empty since the local assembly is turned on.


### How many contigs do you expect? How many do you obtain?

In the original paper, they obtained 28,080 contigs that were greater than 3 kbp. Since I am working with a smaller subset of this DNA data, I am expecting that mt total amount of contigs > 3 kbp, to be smaller than 28,080. 


Command to obtain total number of contigs from my fasta file: grep -c ">" final.contigs.fa


I obtained 346474 contigs.

Command to obtain number of contigs greater than 3kbp: cat final.contigs.fa | grep -v ">" | awk 'length($0) > 3000' | wc -l

Number of contigs greater than 3 kbp: 9744. This is less than the original paper, which was expected.
 

### What is the difference between a ‘contig’ and a ‘unitig’?

A contig is the sequenced reads assembled so the reads overlap and together representing a consensus of DNA. Meanwhile, a unitig is a type of contig where the assembly of fragments can only overlap in one way. Therefore, a unitig may be a correctly assembled part of a contig.  

### What is the difference between a ‘contig’ and a ‘scaffold’?

While contigs are the overlapping reads with gaps, scaffold is a set of contigs that have been orientated correctly in relation to each other. 

### What are the k-mers? 

K-mers are nucleotide sequences of length K. E.g. a K-mer 5 has 5 nucleotides. 

### What k-mer(s) should you use?  What are the problems and benefits of choosing a small kmer? And a big k-mer?

In this case, the recommended k-mers were in the interval between 65-105.
The benfit of small k-mers is that there will likely be more overlaps between them and coverage will be higher.
The benefit of big k-mers is that it will produce an easier de Brujin graph with fewer nodes and computation time will be shorter.  

### Some assemblers can include a read-correction step before doing the assembly. What is this step doing?

In spite of the quality check and trimming, there may still be errors in the sequence reads. Read-correction searches for bases with high coverage where there may be a small fraction of bases that deviates from all the other bases. The read-correction will change these bases so they are the same as the rest at that position. 

### How different do different assemblers perform for the same data?

From the Assemblathon 1 in 2011, where different assemblers on the same data was tested, the results were as following. N50 of the scaffolds ranged from below 10^4 bases to almost 10^7 bases. Coverage ranged from 79% to 98.9%. [Link](https://www.researchgate.net/figure/Coverage-statistics-for-the-top-assembly-from-each-team_tbl3_51650594)

### Can you see any other letter apart from AGTC in your assembly? If so, what are those?

Command to find characters in my fasta file that is only AGTC: cat final.contigs.fa | grep -v ">" | grep -c 'A\|C\|G\|T'
Output: 346474
This values matches number of contigs established earlier. 

When trying to find any "N"s with command: cat final.contigs.fa | grep -v ">" | grep -c "N"
The results is 0. 

Therefore, it is concluded that there are not other characters in the fasta-file that is not A,G,T or C. 


## General thoughts/Discussion


At this stage, it seems that there are no major problems with assembled data since number of contigs seem reasonable. However, a quality check using metaquast must be performed see properly what the assembled data looks like. 


***

# Assembly evaluation


### What do measures like N50, N90, etc. mean?

NX is determined by lining up all the contigs, from longest length to the shortest. NX is then the length of the contig that is detected where the sorted contigs make up X % of all bases in the assembly. So, if the value is N50, it stands for the length of the contig that is detected where the sorted contigs make up 50 % of all bases in the assembly. N90, is the same as N50 but change 50 % to 90 %.  
 
### How can they help you evaluate the quality of your assembly?

It helps estimating the completeness of the genome by giving the distribution of the contig lengths. For example, if estimating N50, you know that at least 50% of the contigs are of that minimum length and that this N50 value is the shortest contig length needed to cover 50% of the genome. This is a quick way of knowing if your assembly consists of many (perhaps too many) short contigs and longer contigs means that there are likely less number of contigs in the assembly. 


### Which measure is the best to summarize the quality of the assembly (N50, number of ORFs, completeness, total size, longest contig ...)

Which measure is the best depends on what you want to accomplish with the assembly. In this case, completeness is highly important since we want the genomes to have enough coverage for species identification and to be able to detect as many genes as possible in order to obtain the metabolic pathways of the organisms. Total size is another important quality has out obtained genomes are expected to have a certain genome size depending on which organism it belongs to. 

### How does your assembly compare with the reference assembly? 

![](https://github.com/TomasCumlin/tomas_c_repository/blob/main/images/assembly.JPG)


It can be seen that the assembly from the original paper has larger contigs.

### What can have caused the differences?

The differences is likely due to that I am working with a subset of the original data.

### Why do you think your assembly is better/worse than the public one?

Because I am working with less data, is is expected that I would smaller contigs. This should be considered worse than the original assembly, since the smaller contigs increase the chance of smaller coverage.

### When running metaQuast for a metagenome, it may happen that very few contigs map back to the reference genomes. Is this expected? Does that mean your assembly is bad? Why?

Since I am working with genomes of uncultivated species, this is expected since it is not a certainty that a suitable reference genome would be available in the database. Because of this, this is not enough to establish if the assembly is bad or not.

## General thoughts/Discussion

The results suggests that there is nothing out of the ordinary for my assembly.


# Binning

### Metabat uses information about the contig coverage and tetranucleotide frequency to classify contigs into bins. What are they? Why are they suitable features to use?

In the assembly, contigs will overlap. Contig coverage gives you number of reads that cover a base of your contig. The more reads overlapping at a base, the higher the coverage and the more certain you can be that the base of your contig is correct.

Tetranucleotides are 4 nucleotides in a row. Tetranucleotide frequency is the frequency of 4 nucleotides of a specific order in a read. This is then a good a way to match contigs since it is expected that the same tetranucleotide frequency originates from the same genome or closely related genome. 

### Check how many contigs you have in your metagenome assembly. And look at how many contigs are in your bins.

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
|**Total**|12064|
|**Genome assembly**|190394|

### Do the numbers add up? Is this expected? What does it mean?

From the metaquast report, it is seen that the assembly consists of 190 394 contigs, while the bins in total only consists of 12 064 contigs.

Metabat's procedure of dataset construction is that it uses a minimum contig size of 2.5kb with 31 overlapped bases. This reduces the number of contigs for the binning tremendously. 

To obtain number of contigs in assembly that are > 2.5.kb:

cat /home/tomasc/genome_analysis_2021/analysis/final.contigs.fa | grep -v ">" | awk 'length($0) > 2500' | wc -l

This gives 13320 contigs which is much closer to 12064.

## General thoughts/Discussion

Overall, when comparing number of contigs in bins with number of contigs larger than 2.5 kbp, there is nothing unexpected. Therefore, I can proceed to to the binning evaluation.

***


# Binning Evaluation

### How does CheckM estimate completeness of your genomes? And the contamination values? Do you think this reflects the actual completeness and contamination of your genomes?

CheckM uses a set of single-copy genes within a phylogenetic lineage. Completeness is based on how many of these marker genes are found in my genome(s). If all genes are found, then completeness is 100 %. Contamination measures if a gene appears more than once in the genome (it's a single-copy gene and is supposed to appear only once). 

It probably doesn't fully reflect the actual completeness and contamination of my genomes. One reason is that there are only a few marker genes used here which may not be enough to fully determine completeness and contamination. Also, my data consists of species with unknown genomes and they are being checked against a reference of known species. 

### What is the difference between the estimates of “contamination” and “heterogeneity”?

Contamination is a measurement of how many times a marker gene appears where a high value indicates contamination. 

Meanwhile, heterogeneity is the proportion of contamination that appear to come from the same species or very closely related species. A low value means that the multiple copies of the marker gene probably originates from divergent species while a high value means that they are from closely related organisms. 

### How precise are the taxonomic ID’s you initially got?

| Taxonimic Rank | Proportion of bins (%) |
|----------------|------------------------|
| Kingdom        | 70.4                   |
| Phylum         | 14.8                   |
| Class          | 3.7                    |
| Order          | 3.7                    |
| Family         | 3.7                    |

The preciseness varies between the bins. As the table shows, the majority of the bins are at kingdom level, followed by the phylum. Only three bins were classified at its class, order or family respectively. 

### Is it useful to have a rough ID of your assembled genome? Why?

Since I am expecting my genomes to be bacteria or archaea, this is useful since I now know that I didn't discover anything unexpected. Also, there may be some metabolic functions or properties that apply to the whole family/order/class which then could give some information about the organisms of my data.

## General thoughts/Discussion

In the original paper, the selected bins had a completeness greater than 61% and all except one bin had a contamination lower than 6%. I've decided to use that as guidance and therefore use these value as thresholds to filter out bins of too low quality. I.e. in the further analysis, I will use the bins with completeness greater than 61% and contamination lower than 6%. 


***
# Annotation

### What types of features are detected by the software? Which ones are more reliable a priori?

In the txt-file, there are statistics relating to the annotated features, which are number of contigs, bases, CDS, rRNA, tRNA and tmRNA per bin. The faa-file gives the protein translated from the CDS sequences. Number of contigs, bases and CDS are the most reliable a priori while the features that are predicted, rRNA, tRNA, tmRNA and proteins will have an uncertainty. 

### How many features of each kind are detected in your contigs? Do you detect the same number of features as the authors? How do they differ?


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


The table summarises the amount of each feature for each bin. Overall, my bins have less contigs compared to the authors' bins. 

### Why is it more difficult to do the functional annotation in eukaryotic genomes?

The genomes of eukaryotes are larger compared to prokaryotic genomes and contain more sequences of non-coding DNA as well as repetitive regions. Therefore, eukaryotic genomes are more complex, thus more difficult to predict function on. Eukaryotes also has alternative splicing, where different isoform protein are derived from the same sequence, which makes it extra difficult to predict the correct protein for that sequence.

### How many genes are annotated as ‘hypothetical protein’? Why is that so? How would you tackle that problem?

| Bin    | Hypothetical proteins | Total predicted proteins | Hypothetical proteins, proportion   (%) |
|--------|-----------------------|--------------------------|-----------------------------------------|
| Bin 2  | 695                   | 1840                     | 38                                      |
| Bin 3  | 616                   | 1302                     | 47                                      |
| Bin 5  | 668                   | 1432                     | 47                                      |
| Bin 8  | 648                   | 1566                     | 41                                      |
| Bin 11 | 1552                  | 2780                     | 56                                      |
| Bin 12 | 1332                  | 2792                     | 48                                      |
| Bin 15 | 2316                  | 3638                     | 64                                      |
| Bin 16 | 1079                  | 1941                     | 56                                      |
| Bin 18 | 699                   | 1169                     | 60                                      |
| Bin 20 | 695                   | 1376                     | 51                                      |
| Bin 23 | 1086                  | 1989                     | 55                                      |
| Bin 25 | 1167                  | 2450                     | 48                                      |
| Bin 26 | 975                   | 2511                     | 39                                      |

As seen in the table, roughly 50% of all annotated genes are hypothetical genes. The reason why proportion of hypothetical genes is so high is because these genomes are from relatively unknown species. During annotation, they are compared to sequences from known species and therefore it will be difficult to predict many genes since these are sequences the algorithms are unfamiliar with, thus many genes will become hypothetical genes because there is no match in the database.

One way to tackle this is to test different annotation softwares that uses different databases for the annotation. 

### How can you evaluate the quality of the obtained functional annotation?

One way is to check the e-value for each protein to see how significant the result is. The lower e-value, the higher the probability that the protein was correctly annotated.

### How comparable are the results obtained from two different structural annotation softwares?

In this case it is difficult to compare two softwares since there is no exact reference genome which both softwares can use. Therefore, the results will be difficult to compare.

## General thoughts/Discussion

Overall, Prokka managed to detect several coding regions of the bins, even though it wasn't possible to predict protein for many of these.


***

# Mapping

### What percentage of your reads map back to your contigs? Why do you think that is?

|Bin|sample_37|mapped (%)|sample_39|mapped (%)| 
| --- | --- | --- | --- | --- |
 
### What potential issues can cause mRNA reads not to map properly to genes in the chromosome? Do you expect this to differ between prokaryotic and eukaryotic projects?

The mRNA is likely to differ from the sequence on the genome it was derived from. The mRNA will have had undergone splicing, where the intron are removed and exons merged together, leading to a different sequence than the original sequence on the genome which may be more difficult to find and map against. The mRNA may also exist in different isoforms, meaning that a limited aligner may be able to map one isoform, but not others. The mRNA also has the added polyA tail at the end, which can disrupt the alignment since it doesn't exist in the original DNA sequence. 

The problem will differ between alignment of prokaryotic and eukaryotic genomes since prokaryotic genomes contain less intron and will have less of this problem, while the eukaryotic genome is much more complex with more introns and repetitive sequences, making it more difficult to map mRNA against it. 


### What percentage of reads map to genes?
### How many reads do not map to genes? What does that mean? How does that relate to the type of sequencing data you are mapping?
### What do you interpret from your read coverage differences across the genome?
### Do you see big differences between replicates?

## General thoughts/Discussion

***

# Post-mapping analyses

### What is the structure of a SAM file, and how does it relate to a BAM file?
### What is the structure of vcf and bcf files?
### How many SNPs and INDELs do you get?
### How is the quality of those variants?
### What is the difference between the variant quality, the mapping quality and the fastq quality?
### How are these variantes distributed along the genome?

***

# Phylogenetic placement 

### How precise are the taxonomic ID’s you got?

I don’t have any taxonomic ID’s for my bins, but the taxonomic ID’s of the other leaves of the phylogenetic tree are at species level. This includes the species that are the closest related to the bins (they are presented under Methods and Results wiki page). 

### How could you improve them?

One way would be to use several databases using my dataset. Then I could get a higher certainty if my taxonomic ID’s are correct. 

### What are the implications of erroneous IDs to the analyses?

If the taxonomic ID’s are incorrect, the conclusion about what species and what metabolic functions the species have, will likely be incorrect. 
