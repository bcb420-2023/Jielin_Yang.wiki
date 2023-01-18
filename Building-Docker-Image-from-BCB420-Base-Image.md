## Objectives
* Building a new Docker image from the BCB420 base image
* Add the additional `DESeq2` and `pheatmap` packages to support differential expression analysis
* Build a container from the new image
* Use the container to complete basic tasks in R

## Time management
**Time estimated**: 1h, **taken**: 2h.

**Start date**: 2023-01-18, **End date**: 2023-01-18.

***

## Procedure and Results
### Objective 1: Building a new Docker image from the BCB420 base image
The new docker image is built from the BCB420 base image, which is available on [Docker Hub](https://hub.docker.com/r/risserlin/bcb420-base-image). The following code directly refers to the base image.

`risserlin/bcb420-base-image:winter2023`

In particular, the based image is used with the tag `winter2023`, which is the current term. We will not use the latest tag, which is the latest version of the base image. Any new version of the new base image will not affect the new image.

* Under the personal repository, a new dockerfile is created. The dockerfile is named `Dockerfile` and is placed in the root directory of the repository. The first line of the dockerfile is as follows:

```dockerfile
FROM risserlin/bcb420-base-image:winter2023
```

* Additionally, new packages are added to the new image. Two packages are added to the new image: `DESeq2` and `pheatmap`. The `DESeq2` package is deposited in Bioconductor, where as `pheatmap` is deposited in CRAN. Here we use different syntax to add the two pakages to the image. The following code is added to the dockerfile.

```dockerfile
* The following code is added to the dockerfile.
# Install DESeq2 from Bioconductor
RUN R -e "BiocManager::install('DESeq2')"

# Install pheatmap from CRAN
RUN install2.r \
    -d TRUE \
    -r 'https://cran.rstudio.com' \
    pheatmap
```
End of the dockerfile.

The construct of the dockerfile is derived from the original dockerfile of the bc420 base image. The original dockerfile is available [here](https://q.utoronto.ca/courses/294979/files/24086816?module_item_id=4315655).

### Objective 2: Build a container from the new image
The new image is built from the dockerfile. The following code is used to build the image.

```bash
docker build 'C:/Users/kirin/OneDrive - University of Toronto/Desktop/bcb420_code/Jielin_Yang'
```
This is a local path, which is the path to the root directory of the repository. Alternatively, the dockerfile is also accessible from the [GitHub repository](https://github.com/bcb420-2023/Jielin_Yang/blob/main/Homework%20assignment%20-%20Docker/Dockerfile). The following code is used to build the image.

```bash
docker build https://github.com/bcb420-2023/Jielin_Yang.git
```
The image is built successfully. The commandline shows the new image name as: `sha256:e9b4f4b41abd398c4d397f80faf6a14e415265d864346d131ac3d4162157a422`
The name of the new image is renamed to be consistent with the naming convention of the base image as well as its documentation from Docker Hub. The following code is used to rename the image.
```bash
docker tag sha256:e9b4f4b41abd398c4d397f80faf6a14e415265d864346d131ac3d4162157a422 kirin26/bcb420_jielin_yang
```

The following code is used to check the new image.
```bash
docker images
```
which shows the new image is successfully built and renamed.

The new image was pushed to the [Docker Hub](https://hub.docker.com/repository/docker/kirin26/bcb420_jielin_yang/).

Navigate to the directory where the files are stored for the container.

To run the new image, the following code is used.
```bash
docker run -e PASSWORD=changeit \
    -v ${pwd}:/home/rstudio/projects \
    -p 1026:8787 \
    kirin26/bcb420_jielin_yang
```
> Error: Cannot use 1026:1026 as the port number. The container can successfully run, but when accessing localhost:1026, the following error message is shown: `This site can’t be reached`.

Sign in with the same credentials: `rstudio` and `changeit`. The new image is successfully run.

### Objective 3: Use the container to complete basic tasks in R
A new R notebook is created in the container, in which the file is saved in the volume located in the specified local directory.

The code for the basic R tasks can be found in the [notebook](https://github.com/bcb420-2023/Jielin_Yang/blob/main/Homework%20assignment%20-%20Docker/Homework%20assignment%20-%20Docker.Rmd).


## Conclusion
Adding new functionalities of a docker image is straightforward. The new image can be built from the base image, and additional packages can be added to the new image. The new image can be run in a container, and the container can be used to complete basic tasks in R. However, the port number to the new image should be considered carefully. The port number should not be used by other applications.

## Outlook
Remember the three steps of creating a new image from a base image: 1) create a dockerfile; 2) build the image; 3) run the image in a container. It is important to remember the syntax of the dockerfile, which is important for building future pipelines for actual projects.

## References
Steipe B. and Isserlin R. (2023) R - Basics. https://bcb420-2023.github.io/R_basics/index.html

Srivastav P. (n.d.) Docker for Beginner. https://docker-curriculum.com/

Yang J. (2023) Account Setup. https://github.com/bcb420-2023/Jielin_Yang/wiki/Account-Setup