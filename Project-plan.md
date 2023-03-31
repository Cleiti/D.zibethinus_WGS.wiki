## Overview
Durian (_Durio zibethinus_) is a tropical fruit native to Southeast Asia. It is characterized by its thorny exterior and distinct odor, which is caused by a complex combination of volatile sulfur compounds, esthers, alcohols add acids[[1]](https://www.nature.com/articles/ng.3972). 

This project aims to replicate Whole Genome Sequencing data analysis of _Durio zibethinus_ from the [article](https://www.nature.com/articles/ng.3972) by Teh et al. from 2017. The analysis includes a draft genome assembly of _Durio zibethinus_ Musang King cultivar using the fruit stalk, and transcriptomics as well as differential expression of different plant organs from Musang King and Monthong cultivars.

## Workflow and Project timeline
The preliminary project plan is shown on the figure below. Any hours not assigned to a task in the workflow will be dedicated to troubleshooting, results analysis and visualization as well as extra analyses, if enough time left.
![dfttne](https://user-images.githubusercontent.com/52427029/228706036-d0180a6f-ead1-402a-9831-3f6820e5e54f.jpg)




## Data Management plan
The raw data consists of compressed genomic illumina reads, genomic PacBio reads and transcriptomic Illumina reads in `.fastq.gz` format. The initial data will be copied to my personal remote storage and will be immmutable. For each program that might affect any data copies will be used. All code and useful results (such as images) produced during this project will be uploaded to this repository. The storage will be ordered according to the following figure (only a part of the directory tree is included). The directories will be arranged according to analysis steps, and will each include a `readme.txt` file. All files will be version controlled through including date (and time if needed) in filenames. Other naming rules will include not using punctuation, spaces and only using capital letters in directory names. Each directory will include a separate directory for code, to keep it separate from the data. Each lab session will be recorded.

- data                             #Symbolic links to all raw data
  - readme.txt
    - illumina_data
    - pacbio_data
    - transcriptome
      - trimmed
      - untrimmed
- Paths.txt                       #File with paths to all useful files
- DNA_prep_illumina               #Results from DNA FastQC, Trimmomatic
- DNA_prep_assembly_pacbio        #Results from Canu
- DNA_mapping                     #Results from BWA
- DNA_post_assembly_mod           #Results from DNA assembly modifications: Pilon, RepeatMasker, QUAST
- DNA_annotation                  #Results from BRAKER
- RNA_prep                        #Results from transcriptome FastQC, Trimmomatic
- RNA_alignment                   #Results from STAR
- test                            #Files for any test code, safe to delete
- D.zibethinus_WGS                #Local git repository, contains all code (also organized by analysis step)