# Overview
After submitting an issue in the [Student Wiki repo](https://github.com/bcb420-2024/Student-Wiki/issues), I got added to the [bcb420-2024](https://github.com/bcb420-2024) organization. I then created a Wiki about myself and a journal to document my progress on the course. I also set up my Docker for reproducible development.

## Objective

- [X] Submit issue in the [Student Wiki repo](https://github.com/bcb420-2024/Student-Wiki/issues) with my GitHub name.
- [X] Set up my Student Wiki Page in the repo that I get added to.
- [X] Start my course journal on my repo wiki.
- [X] Add links to my wiki and repo to the main [Student Wiki](https://github.com/bcb420-2024/Student-Wiki/wiki).
- [X] Download and install [docker](https://www.docker.com/products/docker-desktop).
- [X] Create a new image and container from the [bcb420 Dockerfile](https://hub.docker.com/repository/docker/risserlin/bcb420-base-image).
- [X] Document your progress as a new entry in your journal.

## Estimated Time Commitment

1 hour

# Content

## GitHub-related Setup

1. I submitted an issue in the [Student Wiki repo](https://github.com/bcb420-2024/Student-Wiki/issues) with my GitHub name and got access to the bcb420-2024 organization.
<img width="742" alt="Screenshot 2024-01-09 at 20 28 01" src="https://github.com/bcb420-2024/Yunyi_Cheng/assets/55462866/a4ccfcb7-e189-4505-ade7-d3ce87ceb35d">

2. I then set up my Student Wiki Page in the repo that I get added to and linked my course journal on the repo wiki.

3. Afterwards, I added links to my wiki and repo to the main [Student Wiki](https://github.com/bcb420-2024/Student-Wiki/wiki)
<img width="912" alt="Screenshot 2024-01-09 at 21 28 15" src="https://github.com/bcb420-2024/Yunyi_Cheng/assets/55462866/901db295-1dd1-47fa-b827-469a5c332b1b">.

## Docker Setup

1. Since I am using a laptop with M1 chip, I downloaded and installed the Apple chip version of [docker](https://www.docker.com/products/docker-desktop).

2. Following instructions from [bcb420 Dockerfile](https://hub.docker.com/repository/docker/risserlin/bcb420-base-image), I ran the BCB420 image for ARM64. 

```sh
docker run -e PASSWORD=... -v "$(pwd)":/home/rstudio/projects -p 8787:8787 risserlin/bcb420-base-image:winter2024-arm64
```

With the container running, I clicked on its [port] (http://localhost:8787) and signed in to the RStudio using `rstudio` as the username and my password in the command mentioned above. I created an R notebook `test-notebook`, saved it to the working directory and shut down the container. Then I checked whether I can access the notebook after shutting down the container and restarted the container to reaccess the notebook.
<img width="749" alt="Screenshot 2024-01-09 at 21 41 41" src="https://github.com/bcb420-2024/Yunyi_Cheng/assets/55462866/a12932f3-d053-4d55-bae7-0a0aea52be9d">


# Conclusions and Takeaways

- I pulled the general version of the image without specifying tags, and it was incompatible with the ARM64 architecture used by Apple chips. After the first lecture, I realized that I needed the image with a specific tag. Always doublecheck for Apple chip compatibility.

- Now that I have a wiki, remember to document details about coursework progress.

# Future Goals

- [ ] Review R basics and bioinfo basics materials to prepare for the quiz.

# License

This work is licensed under a [[Creative Commons Attribution 4.0 International License](https://creativecommons.org/licenses/by/4.0/)](https://creativecommons.org/licenses/by/4.0/).