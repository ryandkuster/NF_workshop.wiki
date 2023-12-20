# Finding and Selecting Containers

One of the first steps in using existing hosted images is to find them. There are many sites hosting images, but it's important to select signed images from a trusted source. Fortunately, many of the commonly used images in bioinformatics are hosted via the BioContainers community project or similarly curated groups.

Good places to find bioinformatics containers include:
- [quay.io](https://quay.io)
- [dockerhub](https://hub.docker.com)
- [galaxy](https://depot.galaxyproject.org/singularity/) (warning, this index page takes some time to load)


Let's find the first application we want to use in our pipeline, FastQC.

[quay.io BioContainers FastQC](https://quay.io/repository/biocontainers/fastqc)

```
quay.io/biocontainers/fastqc:0.12.1--hdfd78af_0
```

[BioContainers recipes](https://github.com/BioContainers/containers)