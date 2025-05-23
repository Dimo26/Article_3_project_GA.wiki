**Reads quality control**

1. The structure of the FASTQ file includes the sequences and the quality score of the sequence. The format includes 4 lines where the first line includes identifier information about the sequence. The second line includes the sequence itself, the third line includes identifier. The fourth line includes the quality score. The quality is stored in the FASTQ file based on the sequence in the second line. The length of line 4 has an equal length to the sequence in line 2. The quality score determines the likelihood of a base pair being called incorrectly. The higher the score the less likely a base pair is being called incorrectly. An increased score indicates a more reliable sequence of the base pair and hence increased reliability. 

2. Read pre-processing is a method applied using software for different purposes for processing the data in advance of further analysis. The first part of read pre-processing is checking the quality of the RNA and the DNA using FASTQC software. The results are presented in a report with information about basic statistics, GC content and quality.  To improve the quality of sequences trimming software Trimmomatic is applied. Trimmomatic removes the reads with low quality. This results is sequences with improved quality. The quality of trimmed RNA sequences is controlled again using FastQC to ensure that the quality has improved post trimming. 

3. The parameters of interest when we are considering the quality of the sequences is the quality score across all bases. The Phred score on the y-axis needs to be above 28 to ensure high quality where the error probability is very low. Essentially, the higher the Phred score, the lower the error probability leading to a higher per base quality.  

**Genome and Metagenome Assembly**

4. To assemble genomic reads means that the reads are merged together to create longer sequences. This is done to merge the overlapping sequences. The output will be assembled genomes contigs. The purpose is to reconstruct sequencing when there is no reference genome. 

5. I get a log containing information about the runs with details about each step. I get an options.json file containing information about the k-list, cleaning rounds and other settings. Using Quast for assembly evaluation I get information about the N50 and the L50, amount of contigs, length of the contigs and the percentage of GC content. 

6. The first steps of pre-processing and assembly using Megahit generate informative output about the assembly as the data used has a high quality a

7. The amount of contigs expected where many as this indicates that the assembly has worked properly. The amount of contigs obtained for my sample is 191079. 

8. Contigs are made from overlapping sequences to make a continuous sequence. They are made from different paths. Untigs are unique contigs made from a clear path. Scaffolds are several contigs linked together creating a longer sequence with potential gaps. 

9. No, other assemblers are made for different lengths of reads and megahit is used for large data and using a different assembler may influence the results of the assembly and cause inaccurate results. This could be due to missing regions of the sequences or simply are designed for shorter or longer reads which can cause inaccurate statistics. 

10. This means that 98% percent of the genome has been sequenced at a depth of 40X. Where the depth entails that the bases are read 40x. 

11. I would expect N for unknown bases or a gap or a part of the sequence with low coverage but since the quality of the samples were controlled prior to assembly we expect higher coverage and quality of the contigs. 

**Assembly evaluation **

12. The plots given by QUAST give statistical information about the assembled genome in a report. The report includes information about contigs such as the lengths, GC content, total length and the largest contig. The plots in the report give information about the cumulative length, GC content in percent and a histogram representing the final contigs GC content. 

**Binning**

15. The bins created using software Metabat are generated to sort and classify the contigs into different organisms.  The output yields metagenomics bins. 

16. The total number of contigs in my assembly is 191079. The amount of contigs in my 26 bins are 10210 contigs total. 

a) The numbers don’t add up as it is less than the total of contigs. 

b) Yes, this is expected as only the best contigs ie the longest ones are chosen for binning. 

 **Binning Evaluation**

17. Completeness provides with information about how much of the genome is present. Completeness is high when a bin only contains genome from one organism based on the marker given for the organism. The marker is a genome copy from a linage that is specific to the organisms analysed. If several organisms are found, contamination would be increased as there isn’t only whole genome present. If, however more marker genes are present in a bin the completeness will be high and the contamination would be lower as the other genomes would be recognised by the other maker. The contamination values describe if more than one organism is identified in a bin and hence labelled as a contaminant as the marker copy of a gene used as a reference doesn’t align with that said genome.  I believe it does reflect the actual completeness and contamination of the genomes as the previous methods leading to this step have been tailored to give me accurate results. 

**Annotation**

18. With a functional annotation, we can attach biological function for a genome or a protein sequenced by a genome. Structural function gives us information about the location and structure of the elements in a genome. 

19. The features detected by the software are the locus tag, ftype, length in base pairs, gene and EC number, COG and product.  The products could be proteins or molecules having an essential role in the bacterial metabolic pathway such as ATP or pyvurate kinase. 

20. Eukaryotic genomes have a large genome and require longer computational time. It is also due to the quality of the genome. The genome contains a lot of repetitive regions causing inaccurate results. Genes can also code for variety of proteins making annotation more complex. 

**Phylogenetic placement**

24. The taxonomic IDs that I got where bacteria names included for each high quality bin. 

a) To improve the bins I could include high quality bins only instead of all the bins to get the bins with less contamination and more completeness. This provides us with overall higher quality and increased reliability of the results. Improving the bins means we need to change the parameters and redo binning to gain better distribution in the bins so we can have an increased amount of high quality bins. By applying this method, we can gain more information about more species and can compare the species living in the oxic and hypoxic environments of the Mexican Gulf. 

b) This implies that there were more than one organism genetic material in a bin causing confusion due to the high contamination rate and the low completeness. There could also be a new species not added to the databases making the database choose a similar species due to conserved regions. 

25. Sam is sequence alignment map and BAM is binary aligned map which is a more compressed form of SAM. SAM file can include a header and a sequence aligned following that header. BAM files are compressed SAM files which is very useful when there are large files of which we want to analyse and apply using different bioinformatics tools in the command line.

26. The percentage of reads of which map back to the contigs are all below 1% despite the trimmed and quality checked RNA fasta files. 

27. That there wasn’t a proper match between my RNA and the reference genome and the same for the DNA sequences despite quality checks. This is due to the filtering the bins to only high quality bins. From the 26 bins, only 5 met the criteria of over 76% completeness and low contamination percentage. The low mapping is due to the uneven content in each bin where one bin had more information than the other. By repeating the analysis and changing the k-parameters maybe we can achieve improved results for the bins. 

**Read counting**

29.The lack of statistical power from differential expression analysis is due to the diversity of the species, since we have a lot of data the errors also increase making it difficult to improve the statistical power. 

30. The distribution count per gene is very low for both sample SRR4342137 as seen in plot 1 and sample SRR4342139 as seen in plot 2.  Most genes are not expressed or expressed at a very low rate this could mean that the genes in the oxic and hypoxic conditions aren’t highly expressed. This could be due to the fact that the trimmed RNA was compared to the 5 prokka files of the best quality bins. This could have caused a mismatch in the comparison and hence the activity analysis only provided information for the best quality bins and not for all the 26 bins found for the genome. 

![image](https://github.com/user-attachments/assets/f8c9c379-5f98-4b40-b5ca-0f99d1f34098)

Plot 1. Sample SRR4342137 distribution count per gene. 

![image](https://github.com/user-attachments/assets/83fbc17e-3b35-415d-9a2b-37fec03b43b9)

Plot 2. Sample SRR4342139 distribution count per gene.

