The following document describes the detailed workflow and results of the analyses.

Please refer to the following diagram for clearer understanding of the workflow and the order in which the analysis steps were performed.

![Untitled Diagram (2)](https://github.com/Cleiti/D.zibethinus_WGS/assets/52427029/0ad68d07-3566-461c-b2d4-935b4b898c95)

The code included in this wiki is only the _example commands_. These are often given only for one out of three scaffolds to avoid making this text unreadable. The full job files with imports, file management (including _all_ the cd commands) and slurm details can be found in the codefiles.

## Raw data

This project used three kinds of input raw data: genomic short Illumina reads and genomic long PacBio reads, as well as transcriptomic short Illumina reads. All the input files were in **.fq.gz** format

The given input data belonged to three different scaffolds (6, 10 and 11). All analyses up to feature counting are performed for all three of these scaffolds, using either separate code files or one for all. For the last two steps of the analysis, due to lack of time, only results from scaffold 10 are used.

The reads represent nine different combinations of two plant cultivara (Musang King or Monthong) and four plant organs, corresponding to a specific experiment ID. These are presented below:

- SRR6040092  Musang King leaf
- SRR6040093  Musang King root
- SRR6040094  Musang King aril
- SRR6040095  Musang King aril
- SRR6040096  Musang King stem
- SRR6040097  Musang King aril
- SRR6156066  Monthong  aril
- SRR6156067  Monthong  aril
- SRR6156069  Monthong  aril

## Short reads preprocessing

Raw illumina reads, both genomic and transcriptomic, were Quality Controlled, trimmed, and Quality Controlled again. The programs used were **FastQC** and **Trimmomatic**. <br>
QC parameters: <br>
- 6 threads <br> <br>
Initial QC code:<br>
`fastqc -o ~/GenomeAnalysis/DNA_prep_illumina/ -t 6 *`<br>
Trimming parameters: <br>
- Paired end reads<br>
- Illumina Tru-seq3 adapters removed<br>
- Leading and trailing bases below quality 3 removed<br>
- Reads shorter than 36 bases removed<br>
Trimming code: <br>
`trimmomatic PE SRR6058604_scaffold_06.1P.fastq.gz SRR6058604_scaffold_06.2P.fastq.gz illumina_scaffold06.paired.forward.trimmed.fastq.gz illumina_scaffold06.unpaired.forward.trimmed.fastq.gz illumina_scaffold06.paired.reverse.trimmed.fastq.gz illumina_scaffold06.unpaired.reverse.trimmed.fastq.gz ILLUMINACLIP:TruSeq3-PE.fa:2:30:10 LEADING:3 TRAILING:3 MINLEN:36` <br> 
Post-trim QC: <br>
`fastqc -o ~/GenomeAnalysis/DNA_prep_illumina/fastq_trimmed -t 6 *`

Transcriptome reads were preprocessed in the same way. Fastqc parameters: 10 threads, running from raw file folders for trimmed and untrimmed reads each. Reads from only one experiment (SRR6040095) needed trimming, trim run with the same parameters as above.<br>
`fastqc -o /home/juliasul/GenomeAnalysis/RNA_prep/fastQC_initial/fastqc_initial_repeat -t 10 *`<br>
`trimmomatic PE SRR6040095_scaffold_06.1.fastq.gz SRR6040095_scaffold_06.2.fastq.gz RNA_sc06.paired.forward.trimmed.fastq.gz RNA_sc06.unpaired.forward.trimmed.fastq.gz RNA_sc06.paired.reverse.trimmed.fastq.gz RNA_sc06.unpaired.reverse.trimmed.fastq.gz ILLUMINACLIP:TruSeq3-PE.fa:2:30:10 LEADING:3 TRAILING:3 MINLEN:36`<br>
`fastqc -o /home/juliasul/GenomeAnalysis/RNA_prep/fastQC_trimmed -t 10 RNA_sc06* RNA_sc10* RNA_sc11*`  

The genomic reads passed QC well, while transcriptomic reads did not (both before and after trimming), failing among others in metrics of overrepresenteed sequences and per sequence GC content. The analysis was nevertheless continued with the same data, due to lack of any other data or time.

## Assembly

The initial assembly was made using long genomic PacBio reads in software **Canu**. No initial preprocessing was made, because Canu includes a QC. <br> 
Canu parameters:<br>
- max threads 10<br>
- no algorithms are run using grid control<br>
- genome size for selected scaffold (here sc11) 23775123 base pairs. (from metadata)<br>
The following command was used: <br>
`canu -maxThreads=10 -useGrid=false -p pacbioassembly_scaffold11 -d . genomeSize=23775123 -pacbio SRR6037732_scaffold_11.fq.gz` <br>
The command outputs a **.fasta** file with an assembly. 

## Assembly improvement

The assembly based on genomic long reads was further improved using genomic short reads. The reads were first indexed and aligned to the assembly using software **BWA** with options **index** and **mem** (10 threads), creating an alignment file in **.sam** format: <br>
`bwa index pacbioassembly_scaffold06.contigs.fasta`<br>
`bwa mem -t 10 pacbioassembly_scaffold06.contigs.fasta /home/juliasul/GenomeAnalysis/DNA_prep_illumina/trimmomatic/illumina_scaffold06.paired.forward.trimmed.fastq.gz  /home/juliasul/GenomeAnalysis/DNA_prep_illumina/trimmomatic/illumina_scaffold06.paired.reverse.trimmed.fastq.gz > /proj/genomeanalysis2023/nobackup/work/jusu_bwa/scaffold06/aligned_scaffold06.sam` <br>
The alignment was converted to a compressed format **.bam**, as well as sorted by position and indexed, using **SAMtools** (10 threads, input in SAM format): <br>
`samtools view -S -@ 10 -b scaffold06/aligned_scaffold06.sam > aligned_scaffold06.bam` <br>
`samtools sort -o aligned_scaffold06_sorted.bam -@ 10 aligned_scaffold06.bam` <br>
`samtools index -@ 10 aligned_scaffold06_sorted.bam` <br>

The initial assembly was subsequently corrected with the alignment using software **Pilon** (10 threads, vcf gile generated). <br>
`java -jar /sw/bioinfo/Pilon/1.24/rackham/pilon.jar --genome pacbioassembly_scaffold11.contigs.fasta --bam aligned_scaffold11_sorted.bam --output assembly_corrected_scaffold11 --outdir ./pilon_scaffold11 --vcf --threads 10`

The final assembly was Quality Controlled using **QUAST** (10 threads, eukaryote genome, circos plot generated, gene finding with GeneMark-ES applied, conserved gene finding with BUSCO applied) and the sequence repeats were softmasked using **RepeatMasker** (10 threads, taxonomical group rosids, return html results).<br>
`quast.py -t 10 -e --circos -f -b assembly_corrected_scaffold06.fasta`<br>
`RepeatMasker -pa 10 -species rosids -html -dir repeatmasker/scaffold06 assembly_corrected_scaffold06.fasta`

The final assembly of scaffold 10 consists of 614 contigs, all of which more than 1000bp in size and have GC content of 31.44%. The following plots generated by **QUAST** describe the cumulative length of contigs and the GC content distribution in the assembly:

![image](https://github.com/Cleiti/D.zibethinus_WGS/assets/52427029/118c39bf-65a6-494a-951f-4fc7216e3c66)
![image](https://github.com/Cleiti/D.zibethinus_WGS/assets/52427029/bcb48f32-e950-4eb6-90f5-0be37e11e5ef)

## Genome annotation

The transcriptome reads were aligned (splice-aware) to the final genome assembly using **STAR**. <br>
Indexing parameters: <br>
- 10 threads<br>
- custom value 11 of genomeSAindexNbases for very small genome (since genome size is only one scaffold), calculated using the following formula: min(14, log2(GenomeLength)/2 - 1).<br>
`STAR --runThreadN 10 --runMode genomeGenerate --genomeDir /proj/genomeanalysis2023/nobackup/work/jusu/jusu_STAR/genomeindex/sc06 --genomeFastaFiles assembly_corrected_scaffold06.fasta.masked --genomeSAindexNbases 11`<br>
Alignment parameters (the alignment command was written separately for each run for each scaffold. Only one of these is demonstrated here):<br>
- 10 threads<br>
- output file type BAM to save storage<br>
- output files sorted by coordinate<br>
- output unmapped reads within the main output file<br>
- use standard output file attributes<br>
- input gzipped files -> read with zcat<br>
`STAR --genomeDir /proj/genomeanalysis2023/nobackup/work/jusu/jusu_STAR/genomeindex/sc06 --runThreadN 10 --readFilesIn SRR6040092_scaffold_06.1.fastq.gz SRR6040092_scaffold_06.2.fastq.gz --outFileNamePrefix proj/genomeanalysis2023/nobackup/work/jusu/jusu_STAR/align/sc06/SRR.92/SRR_92_sc06_aligned --outSAMtype BAM SortedByCoordinate --outSAMunmapped Within --outSAMattributes Standard --readFilesCommand zcat`

The alignment file was compressed, sorted and indexed using **SAMtools** as in the previous step. <br>
`samtools view -S -b sc06/SRR.66/SRR_66_sc06_aligned--outSAMtypeAligned.out.sam > /proj/genomeanalysis2023/nobackup/work/jusu/jusu_STAR/align/bamfiles/SRR_66_sc06.bam` <br>
`samtools sort -o bamfiles_sorted/SRR_66_sc06.bam SRR_66_sc06.bam`<br>
`samtools index SRR_66_sc06.bam`

Next, the final genome was annotated using the alignment files, with software **BRAKER**. This produced feature files in **.gtf** and **.gff** formats. <br>
Braker parameters: <br>
- use existing species files if already ran braker<br>
- use softmasking (repeats written in lowercase rather than replaced with N's)<br>
- 10 threads<br>
- construct UTR training examples using BAM files<br>
`braker.pl --useexisting species=D_zibethinus --genome=/proj/genomeanalysis2023/nobackup/work/jusu/jusu_quast/repeatmasker/scaffold10/assembly_corrected_scaffold10.fasta.masked --softmasking --bam=$bamdir/SRR_66_sc10.bam,$bamdir/SRR_67_sc10.bam,$bamdir/SRR_69_sc10.bam,$bamdir/SRR_92_sc10.bam,$bamdir/SRR_93_sc10.bam,$bamdir/SRR_94_sc10.bam,$bamdir/SRR_95_sc10.bam,$bamdir/SRR_96_sc10.bam,$bamdir/SRR_97_sc10.bam	--cores=10 --UTR=on`

## Feature counting and differential expression analysis

Genomic features were counted from the **.gtf** file using **HTseq**. With a bash pipe, the command outputs a .txt file with counts. <br>
Htseq parameters: <br>
- input format BAM<br>
- input data is not stranded (a read is considered to be overlapping with a feature regardless of which strand it's on)<br>
- input data sorted by position (coordinate)<br>
`bam=/proj/genomeanalysis2023/nobackup/work/jusu/jusu_STAR/align/bamfiles/bamfiles_sorted
gtf=/proj/genomeanalysis2023/nobackup/work/jusu/jusu_braker/sc10/braker/Sp_4/GeneMark-ET
htseq-count -f bam -s no -r pos $bam/SRR_66_sc10.bam $bam/SRR_67_sc10.bam $bam/SRR_69_sc10.bam $bam/SRR_92_sc10.bam $bam/SRR_93_sc10.bam $bam/SRR_94_sc10.bam $bam/SRR_95_sc10.bam $bam/SRR_96_sc10.bam $bam/SRR_97_sc10.bam $gtf/genemark.gtf > /home/juliasul/GenomeAnalysis/count_features/sc10_count.txt`

The resulting count file was used for expression comparison between the different cultivars and different plant organs using R package **DEseq2**. The code is too large to present here, but can be found in the codefile deSEQ.r. For each analysis, three graphs were created to represent the result: an MA-plot, PCA-plot and an expression heatmap. Due to lack of time, names of the most expressed genes were not retrieved via **eggNOGmapper** and were instead borrowed from a classmate working on the same project. These gene names are used in heatmaps.

MA-plot for expression analysis between cultivars: 
![image](https://github.com/Cleiti/D.zibethinus_WGS/assets/52427029/67e882da-40fe-4c63-833a-a10b17577ad2)
In the plot, each dot represents a gene and red dots specifically represent genes with p-value > 0.1. The y-axis is -- and x-axis shows average expression in all samples. The plot suggests quite high differences in expression patterns between the two cultivars, and also has interestingly straight lines in the left corner, which is not exactly normal for this kind of plots. The values are not either evenly dispersed in relation to the x-axis. Similar conclusions are true about the MA-plot for the plant organs expressions, below.

PCA-plot for for expression analysis between cultivars: 
![image](https://github.com/Cleiti/D.zibethinus_WGS/assets/52427029/4561cd87-0355-4d9b-b81f-33064ed92ddb)

Heatmap for for expression analysis between cultivars: 
![image](https://github.com/Cleiti/D.zibethinus_WGS/assets/52427029/4d6af4f4-bf30-47a4-beb8-65e5fa58da36)

MA-plot for expression analysis between plant organs: 
![image](https://github.com/Cleiti/D.zibethinus_WGS/assets/52427029/96ac5e99-dd83-4948-8968-83bf48006340)

PCA-plot for for expression analysis between plant organs:
![image](https://github.com/Cleiti/D.zibethinus_WGS/assets/52427029/dc76db92-c935-41f2-ad4d-41f0acb3dbfc)

Heatmap for for expression analysis between plant organs: 
![image](https://github.com/Cleiti/D.zibethinus_WGS/assets/52427029/5b1a6542-8c1d-4335-8780-96d240d0bbb4)

## Conclusions
Genome assembly results are good. However, the results of the expression analysis are less satisfactory. The expresison heatmaps show much larger difference between different cultivars than plant organs which is the opposite of the expected result, the since different plant organs have drastic functional differences, unlike the different cultivars. The best option would be redoing differential expression analysis with more time, and preferably checking the quality of annotation results.

