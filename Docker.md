# Overview
Create a personal image, add custom libraries, implement an RNotebook (which simulates gene expression and calculates fold change) for demo purposes, and use version control.

## Objective

- [X] Create your own Docker image built from the course base docker image [bcb420-base-image](https//hub.docker.com/repository/docker/risserlin/bcb420-base-image).
- [X] Add additional libraries to the image:
* [DESeq2](https://bioconductor.org/packages/release/bioc/html/DESeq2.html)
* [pheatmap](https://cran.r-project.org/web/packages/pheatmap/pheatmap.pdf)
- [X] Create a container with my Docker image.
- [X] Use your image to create a basic RNotebook that does the following-
* Create a 5 by 10 matrix of random integers
* Define column names as cond1, cond2, cond3, cond4, cond5, ctrl1, ctrl2, ctrl3, ctrl4, ctrl5
* Define row names as gene1, gene2, gene3 ...
* Compute the fold change for each gene.
- [X] Push the Docker file and the basic RNotebook to my GitHub repo.
- [X] Document your progress as a new entry in your journal.

## Time Commitment

| Estimated| Actual |
| -------- | ------- |
| 45 min  | 1 hour    |

# Content

## Create Personal Docker Image

1. I used text editor to create a new text file named `Dockerfile`

2. In the `Dockerfile` I added the following lines:
```
# Create personal image from BCB420 original image (arm64 version) 
FROM risserlin/bcb420-base-image:winter2024-arm64

# Add the following libraries
RUN R -e 'install.packages(c("pheatmap"))'
RUN R -e 'BiocManager::install(c("DESeq2"))'
```

3. Afterwards, I opened a terminal window at the folder where I saved `Dockerfile` and ran the following commands:

```

```

## RNotebook Implementation


# Conclusions and Takeaways



# Future Goals



# License

This work is licensed under a [Creative Commons Attribution 4.0 International License](https://creativecommons.org/licenses/by/4.0/).