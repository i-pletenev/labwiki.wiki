# Contents
1. [Core papers](#Core-papers)
1. [Common software](#Common-software)
1. [Data preprocessing](#Data-preprocessing)
1. [TAD calling](#TAD-calling)
1. [Compartment calling](#Compartment-calling)
1. [Scaling plots](#Scaling-plots)
1. [Rabl configuration](#Rabl-configuration)

# Core papers
| Title (with link) | Description |
|---|---|
|[The Hitchhiker's Guide to Hi-C Analysis: Practical guidelines](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC4347522/) | Guidelines for analyzing and interpreting Hi-C data |

# Common software
| Software | Language | Description | Source | Usage example |
|---|---|---|---|---|
|`cooler`| python and bash | A support library for `.cool` format (commonly used format to store Hi-C data). | https://github.com/open2c/cooler |

# Data preprocessing
 
## Software
| Software | Language | Description | Source | Usage example |
|---|---|---|---|---|
| `distiller-nf` | nextflow |---| https://github.com/open2c/distiller-nf | [here](#distiller-nf)
## Practice
### distiller-nf

# TAD calling

# Compartment calling

# Scaling plots

# Rabl configuration
## Software
| Software | Language | Description | Source | Usage example |
|---|---|---|---|---|
| `average_rabl_share.py` | python | Custom script to plot average Rabl configuration plots for: 1) all pairs of chromosomes; 2) all trans contacts of a particular chromosome | [link](https://gist.github.com/i-pletenev/f86df64de4c7b589f64037a0de174994) | 