# Building Containers with Docker

So far we've been pulling existing signed images using Singularity. We've learned how to run these containers using `shell` and `exec`, and we've even seen that docker images usually seem to run fine via Singularity.

Although we *could* use a pre-existing container for the splice-aware alignment software [STAR](https://github.com/alexdobin/STAR), we're going to create and host our own image using Docker. Why use Docker and not Singularity? Aside from gaining a well-rounded skillset, Docker seems to play well on both MacOS and Windows, while Singularity isn't yet optimized for MacOS.

## Installing Docker Desktop and Creating DockerHub account

[Docker Desktop](https://www.docker.com/products/docker-desktop/)

## Creating a Dockerfile for STAR

From the "Compiling from Source" documentation for STAR, we see:

```
git clone https://github.com/alexdobin/STAR.git

cd STAR/source
make STAR
```



⚠️ Images require the package "procps" in order to run successfully in Nextflow.