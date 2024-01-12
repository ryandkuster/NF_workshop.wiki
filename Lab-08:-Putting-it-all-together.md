# Putting it all together

If you inspect `exercises/08_putting_it_all_together`, you'll see a Nextflow pipeline using the same organization we used in labs 4 and 6.

In `main.nf`, we first state that we're using DSL2, then import the modules containing all of our processes for a simplified RNA-Seq pipeline.

```
nextflow.enable.dsl=2

include { FASTQC     } from "./modules/fastqc.nf"
include { MULTIQC    } from "./modules/multiqc.nf"
include { STAR_INDEX } from "./modules/star.nf"
include { STAR_MAP   } from "./modules/star.nf"
```

Now let's see our workflow.

```
workflow {

    if (params.fastq_seqs) {
        if (!params.skip_qc) {
            ch_fastqs = Channel.fromFilePairs("${params.fastq_seqs}/*read{1,2}.fastq.gz", checkIfExists: true, flat:true)
            FASTQC(ch_fastqs)
            MULTIQC(FASTQC.out.ch_fastqc.collect())
        }
        STAR_INDEX(params.genome, params.annot)
        STAR_MAP(ch_fastqs, STAR_INDEX.out.star_idx)
    }
}
```

Our workflow checks if the `params.fastq_seqs` variable is defined within an `if` block. A second, nested if block allows for an optional fastqc and multiqc quality control statistics (toggled on or off with `params.skip_qc`).

:star: What is the new operator we use in this workflow? How can we see what the structure of this channel might be?

:star:Take a moment to see if you can tell where every `params` parameter is coming from.




Look at the `nextflow.config` file.

:star: Notice anything new?

```
params {
    fasta_seqs = false
    skip_qc = false
}

process {
    publish_dir = "${params.publish_dir}"
        withLabel: star {
            cpus = 2
        }
}

singularity {
    enabled = true
    cacheDir = "${HOME}/singularity/"
    autoMounts = true
}

report {
    enabled = true
    file    = "${process.publish_dir}/summary/report.html"
}

timeline{
    enabled = true
    file    = "${process.publish_dir}/summary/timeline.html"
}
```