# Aim of the project
This project aims to attempt to recreate the results of the article "The draft genome of tropical fruit durian (_Durio zibethinus_)" by Teh et al. [1] In doing this, the aim is to create a draft genome assembly as well as to perform a transcriptome analysis to observe possible up-/downregulations between different plant organs and species. Possible paleoploidizations will also be observed and compared to related species to compare function and phylogeny. 

## Questions to be answered by the research
The questions to be answered are how the genome of durian looks, if there are any up-/downregulations as compared to related species, and if any paleoploidizations can be found as well as how these might relate to function and phylogeny. 

# Type of analysis 
FALCON [2] and CANU [3] will be used to create a genome assembly from the PacBio long reads. This assembly will be further refined using Arrow and corrected in Pilon [4] by using the Illumina short reads. RepeatModeler [5] will then be used to annotate the genome assembly, and Maker [6] will be used for gene prediction. Following this the result should be a draft genome for durian available. 

When constructing the transcriptome the RNA-seq reads will have contaminants removed by using trim_galore [7]. Alignment will be done in HiSat [8]. Transcripts will then be created from the resulting alignment using StringTie [9], where redundancies will also be merged. 

As for the phylogeny analysis, first gene family clustering must be performed, which will be done in OrthoMCL [10], followed by codon alignment in MUSCLE [11] and further processing in Gblocks [12]. The phylogeny analysis itself will then be performed in BEAST2 [13]. 

Synteny between genes will be detected using MCScan [14] and CoGe Comparative Genomics Platform [15], where Ks rates will be calculated. This is done to be able to detect whole-genome duplications, which can be used to analyze paleoploidization. The gene families previously generated in OrthoMCL can then be used to compare genes between species, followed by BEAST2 to calculate the phylogenetics of these genes. 

## Software to be used
The following software will be used to perform the various parts of the project. 

### Genome assembly
FALCON, CANU, Arrow, Pilon, RepeatModeler, Maker. 

### Transcriptome assembly
trim_galore, HiSat, StringTie. 

### Phylogeny analysis
OrthoMCL, MUSCLE, Gblocks, BEAST2. 

### Synteny and paleoploidization via whole-genome duplication
MCScan, CoGe Comparative Genomics Platform, OrthoMCL, BEAST2. 

## Time bottlenecks (and will any analyses be time sensitive)
CANU has a long run time (ca. 17 hours) which will have to be considered. 

# Project time frame 
The project will be running over approximately 2 months, that is until the final presentation deadline on the 18th of May. 

## Checkpoints for finishing analyses
The analyses must be completed approximately 1 week before the final presentation is due, to allow for enough time to plan said presentation. 

## When must all software have finished running so analysis can begin
The time required for analysis is as of now unknown, but having at least three weeks for this is likely a good idea and thus all software must have finished running ca. 21st of April or at the latest ca. one week later at 28th of April. This leaves ca. 2 - 3 weeks of time left over for analysis. 

# Types of data that will be handled
The durian samples for genomic analysis were collected from fruit stalk tissue from the strain known as Musang King. For the transciptomic analysis more types of samples were used; Musang King fruit arils, Monthong fruit arils, Puang Manee fruit arils, stem, root, and leaf tissues. Validation studies used samples from durian fruit. These tissues were collected at different stages of ripening so any differences between these stages could be observed too. 

Genome was sequenced using PacBio (which will be used for the genome assembly), and a genomic library was created with Illumina. RNA-seq library was also created using Illumina, while the RNA itself was extracted using PureLink RNA mini kit. 

Thus the output from the genome sequencing will be PacBio single-molecule long reads, and following the assembly they will be in FASTA format. 

## Space to store the data
As of now the space required to store the data is not yet known, but special consideration will be taken to this as the project advances and data will be managed as necessary to make efficient use of storage space. 

# Data organization
All data documents will have an associated metadata document that explains it in further detail. Folders will in turn also have README documents that explain what goes into them and what they mean. New documents generated during a work session will be placed in a folder specifying what date it was produced so as to easier identify what happened when and to be able to track different version. New versions will also be backed up and kept track of via GitHub repository. 

Folder names and file names will start with numbers so version history can be easily and quickly assessed. 

Data and code will be kept in separate directories, however they will be organized and named so they are easily accessible from the other and it is easy to understand which ones are associated with each other. The raw data files will not be renamed, however later processed files will have more informative names for clarity's sake. 

Data files will be compressed as the available storage space is limited and many of the data files to be used are quite large. 

# References
[1] Teh, B., Lim, K., Yong, C. et al. The draft genome of tropical fruit durian (Durio zibethinus). Nat Genet 49, 1633–1641 (2017). https://doi.org/10.1038/ng.3972

[2] Chin, Chen-Shan et al. Phased diploid genome assembly with single-molecule real-time sequencing. Nature methods vol. 13,12, 1050-1054 (2016). https://doi.org/10.1038/nmeth.4035

[3] Koren S, Walenz BP, Berlin K, Miller JR, Bergman NH, Phillippy AM. Canu: scalable and accurate long-read assembly via adaptive k-mer weighting and repeat separation. Advance March 15, (2017). https://doi.org/10.1101/gr.215087.116

[4] Walker BJ, Abeel T, Shea T, Priest M, Abouelliel A, Sakthikumar S, et al. Pilon: An Integrated Tool for Comprehensive Microbial Variant Detection and Genome Assembly Improvement. PLoS ONE 9,11, (2014). https://doi.org/10.1371/journal.pone.0112963

[5] Flynn, Jullien M et al. RepeatModeler2 for automated genomic discovery of transposable element families. Proceedings of the National Academy of Sciences of the United States of America vol. 117,17, 9451-9457 (2020). https://doi.org/10.1073/pnas.1921046117

[6] Cantarel, Brandi L et al. MAKER: an easy-to-use annotation pipeline designed for emerging model organism genomes. Genome research vol. 18,1, 188-96 (2008). https://doi.org/10.1101/gr.6743907

[7] Krueger F, Trimgalore (2021), GitHub repository, https://github.com/FelixKrueger/TrimGalore

[8] Kim, Daehwan et al. HISAT: a fast spliced aligner with low memory requirements. Nature methods vol. 12,4, 357-60 (2015). https://doi.org/10.1038/nmeth.3317

[9] Pertea, Mihaela et al. StringTie enables improved reconstruction of a transcriptome from RNA-seq reads. Nature biotechnology vol. 33,3, 290-5 (2015). https://doi.org/10.1038/nbt.3122

[10] Li, Li et al. OrthoMCL: identification of ortholog groups for eukaryotic genomes. Genome research vol. 13,9, 2178-89 (2003). https://doi.org/10.1101/gr.1224503

[11] Edgar, R.C. MUSCLE: a multiple sequence alignment method with reduced time and space complexity. BMC Bioinformatics 5, 113 (2004). https://doi.org/10.1186/1471-2105-5-113

[12] Castresana J. Selection of Conserved Blocks from Multiple Alignments for Their Use in Phylogenetic Analysis. Molecular Biology and Evolution vol. 17,4, (2000). https://doi.org/10.1093/oxfordjournals.molbev.a026334

[13] Bouckaert, R., Heled, J., Kühnert, D., Vaughan, T., Wu, C-H., Xie, D., Suchard, MA., Rambaut, A., & Drummond, A. J. BEAST 2: A Software Platform for Bayesian Evolutionary Analysis. PLoS Computational Biology, 10,4, (2014). https://doi.org/10.1371/journal.pcbi.1003537

[14] Wang, Yupeng et al. MCScanX: a toolkit for detection and evolutionary analysis of gene synteny and collinearity. Nucleic acids research vol. 40,7 (2012). https://doi.org/10.1093/nar/gkr1293

[15] Lyons, Eric et al. Finding and comparing syntenic regions among Arabidopsis and the outgroups papaya, poplar, and grape: CoGe with rosids. Plant physiology vol. 148,4, 1772-81 (2008). https://doi.org/10.1104/pp.108.124867