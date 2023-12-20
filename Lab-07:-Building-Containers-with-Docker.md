# Building Containers with Docker

So far we've been pulling existing signed images using Singularity. We've learned how to run these containers using `shell` and `exec`, and we've even seen that docker images usually seem to run fine via Singularity.

Although we *could* use a pre-existing container for the splice-aware alignment software [STAR](https://github.com/alexdobin/STAR), we're going to create and host our own image using Docker. Why use Docker and not Singularity? Aside from gaining a well-rounded skillset, Docker seems to play well on both MacOS and Windows, while Singularity isn't yet optimized for MacOS.

## Installing Docker Desktop and Creating DockerHub account

The following steps are completely optional, but if you foresee yourself creating custom images these practices should be beneficial.

First, you'll need to install the desktop app and CLI tools for [Docker Desktop](https://www.docker.com/products/docker-desktop/).

Then, you'll need to create a free account at [DockerHub](https://hub.docker.com).

### Creating a Dockerfile for STAR

Per the "COMPILING FROM SOURCE" documentation for STAR, we see:

```
git clone https://github.com/alexdobin/STAR.git

cd STAR/source
make STAR
```

This tells us that if we want to create an image from scratch, at bare minimum we will require `git` and `make`. If you've ever compiled software from source before, you know that the make command is dependent on your system's compiler and maybe a handful of other common packages. 


⚠️ Images require the package "procps" in order to run successfully in Nextflow.