# 0. Conda environments
A separate environment is used for each section of the workflow. Environments can be user-created or shared (e.g., conda activate /home/cns.local/luke.thompson/miniconda3/envs/mg-qc).

## 0.1. Sequence QC and trimming
fastqc,
multiqc,
fastp,
seqkit

`mamba create -n mg-qc -c bioconda fastqc multiqc fastp seqkit`

## 0.2. Coverage and normalization
nonpareil,
bbtools,
seqkit

`mamba create -n mg-coverage -c bioconda -c agbiome nonpareil bbtools seqkit`

## 0.3. Taxonomic and functional diversity
mash,
sourmash,
krona,
humann,
metaphlan,
seqkit

`mamba create -n mg-diversity -c bioconda -c biobakery sourmash krona humann metaphlan seqkit`

## 0.4. Assembly and annotation
spades,
prodigal,
prokka,
kofamscan,
seqkit

`mamba create -n mg-assembly -c bioconda spades prodigal prokka kofamscan seqkit`

## 0.5. Binning, mapping, QC, dereplication, and taxonomy
bowtie2,
minimap2,
maxbin2,
metabat2,
checkm,
drep,
gtdbtk,
seqkit

`mamba create -n mg-binning -c bioconda bowtie2 minimap2 maxbin2 metabat2 drep gtdbtk seqkit
mamba create -n mg-checkm -c auto checkm`