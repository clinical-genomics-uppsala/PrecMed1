# Computer lab 4: Clinical Microbiology

In this lab you will work with published data to explore bioinformatic analyses to answer common questions in clinical microbiology.

## Overview
1. Whole-genome sequencing, epidemiological typing and resistance prediction
2. Metabarcoding & metagenomics for species identification

## Prerequisites

To be added

## Files

The files you will be working with are available on Pelle. Copy the files to your home directory on Pelle:
```
add instructions
```
If you haven't already done so, also download the files to your local computer.
```
add instructions
```

## Assignment 1: Whole-genome sequencing, epidemiological typing and resistance prediction

WIP

## Assignment 2: Metabarcoding & metagenomics for species identification

An important type of diagnostic question is to identify the pathogen behind an infection. NGS methods for species identification include targeted assays, such as 16S amplicon sequencing (metabarcoding), and untargeted assays, such as shotgun metagenomics. Shotgun metagenomics can be used for much more than species identification, but that is outside the scope of this lab.

[Pinzauti et al. (2025)](https://doi.org/10.3389/fcimb.2025.1656171) conducted a clinical study on patients with bloodstream infections in Greece. Blood culture (standard of care) was performed on the samples. Thereafter, samples positive for true bacterial pathogens were subjected to both 16S amplicon and shotgun metagenomic sequencing using Oxford Nanopore. In this exercise you will compare the two types of data and explore what information you can gain with the different methods.

### 1. Understand your amplicon data

The researchers used the primers 27f (5′-TTTCTGTTGGTGCTGATATTGC-AGRGTTYGATYMTGGCTCAG-3′) and 1492r (5′-ACTTGCCTGTCGCTCTATCTTC-CGGTTACCTTGTTACGACTT-3′) to amplify the full-length 16S rRNA gene.

??? info
    The first 22 nucleotides at the 5′ end were added to the primers to serve as the annealing sites for the barcoding primers. To capture the maximum diversity, the 27f primer contains degenerate bases: R=A/G, Y=C/T, M=A/C (see the [full IUPAC table](https://www.bioinformatics.org/sms/iupac.html)).

Move to the directory holding the FASTQ files:
```
cd ~/lab4_micro/Pinzauti_et_al/fastq
```

Have a look in one of the FASTQ files to see if you can find the 1492r primer with linker:
```
zgrep --color -B1 -m 10 ACTTGCCTGTCGCTCTATCTTCCGGTTACCTTGTTACGACTT ERR15108678.fastq.gz
```
Then count the number of occurrences of the 1492r primer:
```
zgrep -c ACTTGCCTGTCGCTCTATCTTCCGGTTACCTTGTTACGACTT ERR15108678.fastq.gz
```
Now take the reverse complement of the 1492r primer and count the number of occurrences:
```
zgrep -c AAGTCGTAACAAGGTAACCGGAAGATAGAGCGACAGGCAAGT ERR15108678.fastq.gz
```

!!! question "Question 1"

    :question:
    **1a.** How many occurrences of the 1492r and reverse-complemented 1492r primer did you find? In which direction are the reads in the FASTQ file?

    :question:
    **1b.** Do the primers appear at the very beginning or end of the reads? If not, why is that?

### 2. Species identification from 16S amplicon data

The 16S samples have been analysed with the [genomic-medicine-sweden/TRANA](https://github.com/genomic-medicine-sweden/TRANA) pipeline. The pipeline performs QC (adapter removal, length and quality filtering), taxonomic classification, and visualization. The tool performing taxonomic classification and estimating abundance is called [emu](https://github.com/treangenlab/emu) and is specialized for nanopore 16S data. Go to the folder with the TRANA output:
```
cd ~/lab4_micro/Pinzauti_et_al/TRANA
```
Now let's look at the same sample as before: `AD003_16S` / `ERR15108678.fastq.gz` and compare the data before and after the TRANA QC steps.

Compare either the text files:
```
less nanoplot_unprocessed/AD003_16S_nanoplot_unprocessed_NanoStats.txt
less nanoplot_processed/AD003_16S_nanoplot_processed_NanoStats.txt
```
Or open the HTML reports:

- `nanoplot_unprocessed/AD003_16S_nanoplot_unprocessed_NanoPlot-report.html`
- `nanoplot_processed/AD003_16S_nanoplot_processed_NanoPlot-report.html`

!!! question "Question 2a"

    :question:
    **2a.** How many reads were there in the sample before and after filtering? How did the mean read length and mean quality change with filtering?

Look at the emu results for a few samples, starting with the relative abundance file:
```
less results/AD003_16S_filtered.fastq_rel-abundance.tsv
```

**Tip:** this command extracts only the most relevant columns and prints them tab-separated:
```
awk -F'\t' -v OFS='\t' '{print $1, $2, $3, $NF}' results/AD003_16S_filtered.fastq_rel-abundance.tsv
```

!!! question "Question 2b"

    :question:
    **2b.** Fill in the most abundant bacterial species and its relative abundance in these samples. Note that emu reports abundance as a fraction (0–1); multiply by 100 to get the percentage.

    | sample | species | abundance (%) |
    | -------- | ------- | ------- |
    | AB037_16S |  |  |
    | AB041_16S |  |  |
    | AD003_16S |  |  |

### 3. Species identification from shotgun metagenomics data

Some of the samples have also been analysed with shotgun metagenomics. These data were analysed with the [nf-core/taxprofiler](https://github.com/nf-core/taxprofiler) pipeline, which provides a range of taxonomic classifiers for shotgun metagenomics data. Taxonomic classification of our data was performed with the [kraken2](https://ccb.jhu.edu/software/kraken2/) classifier. The pipeline can also perform various pre-processing steps on the raw reads, such as host read removal and quality filtering.

Move to the taxprofiler output folder:
```
cd ~/lab4_micro/Pinzauti_et_al/taxprofiler
```

Compare the emu results with kraken2 for the same samples. To look at the kraken2 results:
```
less kraken2/mini-pluspf/AD003_META_PRJEB89897_mini-pluspf.kraken2.kraken2.report.txt
```
Check the [kraken2 documentation](https://github.com/DerrickWood/kraken2/wiki/Manual#sample-report-output-format) to see what the different columns contain.

!!! question "Question 3a"

    :question:
    **3a.** For each sample, fill in the kraken2 relative abundance of the species that was most abundant in the emu results.

    | sample | species | abundance (%) |
    | -------- | ------- | ------- |
    | AB037_META |  |  |
    | AB041_META |  |  |
    | AD003_META |  |  |

    Are there any differences compared with the 16S results?

The 16S data were analysed with a database containing only bacterial sequences. The kraken2 database also contained viral, fungal, protist, and human sequences. Any non-bacterial reads in the 16S analysis will therefore not be assigned a taxon by emu. In our experience with clinical samples, these reads are nearly always of human origin.

Compare the Krona plots for samples AD003 and AB037 (paths relative to `~/lab4_micro/Pinzauti_et_al/`):

- emu: `TRANA/krona/<sample>_16S_krona.html`
- kraken2: `taxprofiler/krona/kraken2_mini-pluspf.html`

!!! question "Question 3b"

    :question:
    **3b.** Compare the % reads with "no hits" in emu with the % reads assigned to "*Homo sapiens*" in kraken2. Fill in the table below.

    | sample | emu Krona % no hits | kraken2 Krona % *Homo sapiens* |
    | -------- | ------- | ------- |
    | AB037 |  |  |
    | AD003 |  |  |

    How would you explain the differences between the two methods?

!!! question "Question 3c"

    :question:
    **3c.** Now compare the bacterial species identified with 16S/emu and shotgun/kraken2 for sample AB037. Describe some of the differences you see.
