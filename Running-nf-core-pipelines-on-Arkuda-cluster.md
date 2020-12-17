Here's the instruction on how to run [nf-core pipelines](https://nf-co.re/pipelines) on Arkuda cluster
# Running the pipeline
> **_NOTE:_** All commands are to be executed on a cluster **HEAD NODE**, not via qsub. Nextflow sends tasks to computing nodes by himself. He's your little bioinformatician, which does all the dirty work for you :)


> **_NOTE:_**  Make sure you have nextflow accessible. For example, I have it installed in a separate conda environment, which I activate prior to running a pipeline.
1. Run **screen** (ctrl-a-d to detach) <br>
`screen -S <screen_name>`
1. **cd** to a working directory.
1. Activate singularity on a head node <br>
`module load singularity/3.6.1`
1. Download **config file** to a working directory <br>
`wget https://raw.githubusercontent.com/i-pletenev/labwiki/main/arkuda.singularity.nfcore.nextflow.config`
1. Modify config if necessary. Read [here](https://www.nextflow.io/docs/latest/config.html) about nextflow config files.
1. Run **nextflow** with additional parameters: `-profile singularity -c arkuda.singularity.nfcore.nextflow.config` <br>

# Example
`nextflow run nf-core/chipseq -profile test,singularity -c arkuda.singularity.nfcore.nextflow.config -r 1.2.1`
