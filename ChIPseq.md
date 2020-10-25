# Contents
1. [Core papers](#Core-papers)
1. [Common software](#Common-software)
1. [Data preprocessing](#Data-preprocessing)

# Core papers
| Title (with link) | Description |
|---|---|

# Common software
| Software | Language | Description | Source | Usage example |
|---|---|---|---|---|

# Data preprocessing
| Software | Language | Description | Source | Usage example |
|---|---|---|---|---|
| nf-core/chipseq (fork) | nextflow | nf-core/chipseq pipeline with added SRA direct download support | [link](https://github.com/agalitsyna/chipseq) | [here](#nf-core-chipseq-fork)

## Practice
### nf-core-chipseq fork
Пример design.csv файла:
```
group,replicate,fastq_1,fastq_2,antibody,control
CP190-S2-jox2017,1,SRR5341686,SRR5341686,CP190,input-S2-jox2017
CTCF-S2-jox2017,1,SRR5341689,SRR5341689,CTCF,input-S2-jox2017
FLAG-S2-jox2017,1,SRR5341691,SRR5341691,FLAG,input-S2-jox2017
input-S2-jox2017,1,SRR5341693,SRR5341693,,
```
Пример запуска:
``` bash
nextflow run main.nf -profile conda --input design.csv --genome dm6 --sra_download
```
Будет здорово, если пригодится и поделитесь опытом использования :))
