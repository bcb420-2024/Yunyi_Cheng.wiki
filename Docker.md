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

```sh
docker build -t yunyicheng/bcb420_image:winter2024-arm64 .
```
<img width="726" alt="Screenshot 2024-01-19 at 21 58 02" src="https://github.com/bcb420-2024/Yunyi_Cheng/assets/55462866/23f0b96a-7c37-4f00-a3ce-2568b5ae1d5a">

```sh
docker run -e PASSWORD=lotba -v "$(pwd)":/home/rstudio/projects -p 8787:8787 yunyicheng/bcb420_image-arm64
```
<img width="725" alt="Screenshot 2024-01-19 at 22 45 34" src="https://github.com/bcb420-2024/Yunyi_Cheng/assets/55462866/eaa6b36a-7e4a-4abc-a121-856261f13149">

4. With the container running, I clicked on its [port](http://localhost:8787/) and signed in to the RStudio using rstudio as the username and my password. I created an R notebook demo_notebook, and start working on it.

## RNotebook Implementation
Please see the file in `HW1` directory of my repository. I initialized a matrix of size 5 * 10, filled out with randomly generated numbers, and set its `colnames` and `rownames`. Then I wrote a function that calculates log fold change using condition means and control means. At last, I incorporated the result into a dataframe.

# Conclusions and Takeaways
* Remember to check version control while modifying files on Docker port RStudio. Change of project could result in file loss.

# Future Goals

[X] Read more about version control on Docker.

# License

This work is licensed under a [Creative Commons Attribution 4.0 International License](https://creativecommons.org/licenses/by/4.0/).