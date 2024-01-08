# Structuring Projects and Inputs

## Inspect project organization

Go to exercise directory `04_structure_and_input` and change to the `pipeline` directory.

This project is organized as follows:

```
.
├── main.nf
├── modules
│   └── fasta_utils.nf
└── nextflow.config
```

Notice that we now have a `modules` subdirectory containing 'fasta_utils.nf'.

Recall that our workshop directory is organized approximately like follows:

```
.
├── README.md
├── exercises
│   ├── 01_intro_to_isaac
│   ├── 02_processes_and_workflows
│   ├── 03_parsing_output
│   ├── 04_structure_and_input
│   ├── 05_singularity
│   ├── 06_nextflow_containers
│   ├── 07_build_container
│   ├── 08_putting_it_all_together
│   └── completed
├── images
│   ├── Nextflow_workshop.pdf
│   ├── nextflow_workshop.png
│   ├── quay_fastqc.png
│   ├── quay_fetch.png
│   └── quay_tags.png
├── misc
│   ├── function_example.R
│   ├── function_example.cpp
│   └── function_example.py
└── raw_data
    ├── fastq_seqs
    └── refs
```