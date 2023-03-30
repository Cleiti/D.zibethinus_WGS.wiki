## Overview
Durian (_Durio zibethinus_) is a tropical fruit native to Southeast Asia. It is characterized by its thorny exterior and distinct odor, which is caused by a complex combination of volatile sulfur compounds, esthers, alcohols add acids[[1]](https://www.nature.com/articles/ng.3972). 

This project aims to replicate Whole Genome Sequencing data analysis of _Durio zibethinus_ from the [article](https://www.nature.com/articles/ng.3972) by Teh et al. from 2017. The analysis includes a draft genome assembly of _Durio zibethinus_ Musang King cultivar using the fruit stalk, and transcriptomics as well as differential expression of different plant organs from Musang King and Monthong cultivars.

## Workflow and Project timeline
The preliminary project plan is shown on the figure below. Any hours not assigned to a task in the workflow will be dedicated to troubleshooting, results analysis and visualization as well as extra analyses, if enough time left.
![workflow GenomeAnalysis to github](https://user-images.githubusercontent.com/52427029/228701368-30bb538e-0f9c-4757-a275-e88abefaf829.jpg | scale=0.5)

## Data Management plan
The raw data consists of compressed genomic illumina reads, genomic PacBio reads and transcriptomic Illumina reads in `.fastq.gz` format. The initial data will be copied to my personal remote storage and will be immmutable. For each program that might affect any data copies will be used. All code and useful results (such as images) produced during this project will be uploaded to this repository. The storage will be ordered according to the following figure (only a part of the directory tree is included). The directories will be arranged according to analysis steps, and will each include a `readme.txt` file. All files will be version controlled through including date (and time if needed) in filenames. Other naming rules will include not using punctuation, spaces and only using capital letters in directory names. Each directory will include a separate directory for code, to keep it separate from the data. Each lab session will be recorded in a Jupyter notebook. 

> data
  > readme.txt
  > Metadata
  > Raw data
    > Illumina
    > PacBio
    > Transciptomic
      > trimmed
      > untrimmed
> Paths.txt # file with paths to all useful files
> DNA_prep_illumina
> PacBio_prep_&_Assembly
> Mapping_illumina_&_PacBio
> PacBio_assembly_correction_&_QC
> DNA_annotation
> RNA_prep
> RNA_alignment
> test # directory with files for testing, safe to delete