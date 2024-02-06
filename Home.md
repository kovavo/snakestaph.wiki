# Example analysis
Here we will run the pipeline to assemble and annotate the genome of *Staphylococcus brunensis*.

## Instalation
Snakestaph depends on workflow manager  [Snakemake](https://snakemake.readthedocs.io/en/stable/getting_started/installation.html#) and package repositories [Bioconda](https://bioconda.github.io/) and [Singularity](https://docs.sylabs.io/guides/3.0/user-guide/installation.html) which needs to be set up before running.

The conda is package managers which will automaticaly download and run any software needed. We begin by instalation of minimal version of conda called Miniconda. Because we will use primarily the bioconda repository, we also need to set up the channels so there is no conflict. Similary the singularity is used to download docker containers.
<br><br>
The next step is to install mamba, snakemake and singularity. Mamba helps conda to find and download packages faster. Snakemake is workflow manager on which is this pipeline based. It automaticaly download necessary software via conda or singularity and run thems as defined.
```
#install miniconda
mkdir -p ~/miniconda3
wget https://repo.anaconda.com/miniconda/Miniconda3-latest-Linux-x86_64.sh -O ~/miniconda3/miniconda.sh
bash ~/miniconda3/miniconda.sh -b -u -p ~/miniconda3
rm -rf ~/miniconda3/miniconda.sh

#initalize miniconda
~/miniconda3/bin/conda init bash
#set up channels for bioconda
conda config --add channels defaults
conda config --add channels bioconda
conda config --add channels conda-forge

#install snakemake and singularity
conda install -n base -c conda-forge mamba
mamba create -c conda-forge -c bioconda -n snakemake snakemake=7.8,singularity

#install snakemake
git clone https://github.com/kovavo/snakestaph/
chmod +x ~/snakestaph/snakestaph.py
```

## Download datasets****
Download some example sequence data form [illumina](https://www.ebi.ac.uk/ena/browser/view/SRR17883359) and [nanopore](https://www.ebi.ac.uk/ena/browser/view/SRR17883358):
```
#Illumina paired end
wget ftp://ftp.sra.ebi.ac.uk/vol1/fastq/SRR178/059/SRR17883359/SRR17883359_1.fastq.gz
wget ftp://ftp.sra.ebi.ac.uk/vol1/fastq/SRR178/059/SRR17883359/SRR17883359_2.fastq.gz
#Nanopore long reads
wget ftp://ftp.sra.ebi.ac.uk/vol1/fastq/SRR178/058/SRR17883358/SRR17883358_1.fastq.gz
#Assembled contigs
wget https://ftp.ncbi.nlm.nih.gov/genomes/all/GCA/022/815/905/GCA_022815905.2_ASM2281590v2/GCA_022815905.2_ASM2281590v2_genomic.fna.gz
```

## Prepare input
Create read.csv. We will assemble the genome three times with different combinations of sequence data.
|STRAIN|RUN|ILLUMINA_R1|ILLUMINA_R2|NANOPORE|NOTE|
|------|---|-----------|-----------|--------|----|
|CCM9024|v1|~/SRR17883359_1.fastq.gz|~/SRR17883359_2.fastq.gz|~/SRR17883358_1.fastq.gz|Run hybrid assembly|
|CCM9024|v2|~/SRR17883359_1.fastq.gz|~/SRR17883359_2.fastq.gz||Run short read only assembly|
|CCM9024|v3|||~/SRR17883358_1.fastq.gz|Run long read only assembly|

Create contigs.csv file for annotation step. 
```
echo "STRAIN,RUN,ILLUMINA_R1,ILLUMINA_R2,NANOPORE,NOTE
CCM9024,v1,~/SRR17883359_1.fastq.gz,~/SRR17883359_2.fastq.gz,~/SRR17883358_1.fastq.gz,Run hybrid assembly
CCM9024,v1,~/SRR17883359_1.fastq.gz,~/SRR17883359_2.fastq.gz,,Run short read only assembly
CCM9024,v1,,,~/SRR17883358_1.fastq.gz,Run long read only assembly" > read.csv
```
<br><br>
Also create contigs.csv We will annotate downloaded genome.
|GENUS|SPECIES|STRAIN|RUN|PATH|NOTE|
|-----|-------|------|---|----|----|
|Staphylococcus|brunensis|CCM9024|v1|~/GCA_022815905.2_ASM2281590v2_genomic.fna.gz||
```
echo "GENUS,SPECIES,STRAIN,RUN,PATH,NOTE
Staphylococcus,brunensis,CCM9024,v1,~/GCA_022815905.2_ASM2281590v2_genomic.fna.gz" > contigs.csv
```

## Run the quality control and assembly modules
The sequence reads need to be checked beforehead to ensure their quality.The first run will be slower because the conda will download all necessary files, which will be located at ~/snakestaph_env. Similary the temporary will be located at ~/snakestaph_shadow. You also can change the locations if necessary.

```
conda activate snakemake
~/snakestaph/snakestaph.py quality -i reads.csv -o snakestaph_output
```
Then check the fastqc and nanostat files located at the  snakestaph_output/reads/qc/
<p align="center"><img src="images/Fastqc_output.png" alt="Fastqc quality control" width="70%"></p>
The quality seems okay. We can assemble the contigs and as input we use the same read.csv file. 
```
~/snakestaph/snakestaph.py assembly -i reads.csv -o snakestaph_output
```
The resulting assemblies are located at snakestaph_output/assembly/. You can use them as input to annotation or skip this step entirely and  use your own assembly from another program as long as it outputs result to fasta.

## Run the annotation module
The snakestaph will use various available software to annotate the genome. It focuses on virulence, resistance factors and mobile elements.

For annotation of assembled contigs:
```
~/snakestaph/snakestaph.py annotation -i contigs.csv -o snakestaph_output
```
The main output is merged genbank file located in /annotation/gb/ You can visualize the annotated regions  with your favorite genome browser.
<p align="center"><img src="images/Ugene_output.png" alt="Ugene genome visualization" width="90%"></p>

You also can use output of any other program and convert it to gff. and insert it into directory in this pattern /annotation/special/{strain}.{program}.gff and rerun the annotation command to add it to merged genbank.

