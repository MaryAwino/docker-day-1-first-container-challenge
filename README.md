# Day 1: Say Hello to Your First Docker Container 🐳

## Overview

This repository documents my hands-on experience completing the Day 1 Docker Challenge by KUZA DEV.

The challenge introduced me to Docker and containerization through practical exercises involving Docker installation, image management, container execution, environment investigation, and resource cleanup.

The goal was to understand how Docker works by executing commands, observing their outputs, and documenting the results.

## Objectives

- Understand Docker and containerization.
- Verify Docker installation and service status.
- Run the first Docker container using Hello World.
- Launch and explore an interactive Ubuntu container.
- Understand the difference between Docker images and containers.
- Inspect running and stopped containers.
- Clean up unused containers and images.

## Technologies and Tools

- Docker Engine
- Docker CLI
- Ubuntu Linux
- Windows 11
- Windows Subsystem for Linux (WSL)
- Visual Studio Code
- Git and GitHub

## Practical Tasks Completed

| Task | Description | Status |
|---|---|---|
| Docker installation | Verified Docker installation | Completed |
| Docker service | Checked Docker service status | Completed |
| Hello World | Executed the first Docker container | Completed |
| Ubuntu container | Launched an interactive Ubuntu Bash shell | Completed |
| Image investigation | Listed locally available Docker images | Completed |
| Container investigation | Inspected running and stopped containers | Completed |
| Resource cleanup | Removed stopped containers and unused images | Completed |

## Docker Images Used

| Image | Purpose |
|---|---|
| `hello-world:latest` | Verified that Docker could successfully run a container |
| `ubuntu:latest` | Explored an interactive Linux environment |

## Key Practical Commands

```bash
sudo docker --version
sudo docker run hello-world
sudo docker run -it ubuntu bash
sudo docker images
sudo docker ps
sudo docker ps -a
sudo docker container prune
sudo docker image prune -a
```

## Cleanup Results

After completing the practical exercises, I removed all stopped containers and unused images.

**Cleanup results:**

- Stopped containers removed: 4
- Remaining containers: 0
- Remaining images: 0
- Total disk space reclaimed: 162.8 MB

## Repository Structure

```text
docker-day-1-first-container-challenge/
│
├── README.md
├── research.md
├── blog.md
├── commands.md
├── cleanup.md
│
└── screenshots/
    └── Docker practical evidence
```

## Documentation

- [Docker Research Questions](research.md)
- [Day 1 Learning Blog](blog.md)
- [Docker Commands and Explanations](commands.md)
- [Docker Cleanup Documentation](cleanup.md)

## Learning Outcomes

Through this challenge, I gained practical experience with:

- Docker images and containers.
- Pulling images from Docker Hub.
- Running interactive containers.
- Exploring Linux environments inside containers.
- Inspecting Docker resources.
- Managing and cleaning up Docker resources.

## Acknowledgement

Thanks to KUZA DEV for providing this hands-on challenge and creating an opportunity to strengthen my practical DevOps skills.

This is one step forward in my journey towards becoming a DevOps Engineer.

**#Docker #DevOps #Containerization #Linux #KUZADEV**


## Screenshots

The following screenshots document the practical steps completed during this challenge:

1. [Docker Version](screenshots/01-docker-version.png)
2. [Docker Service Status](screenshots/02-docker-service-status.png)
3. [Hello World Container](screenshots/03-hello-world.png)
4. [Ubuntu Interactive Container](screenshots/04-ubuntu-interactive-container.png)
5. [Running Containers](screenshots/05-running-containers.png)
6. [All Containers](screenshots/06-all-containers.png)
7. [Docker Images](screenshots/07-docker-images.png)
8. [Container Cleanup](screenshots/08-container-cleanup.png)
9. [Containers Cleaned](screenshots/09-containers-cleaned.png)
10. [Images Before Cleanup](screenshots/10-images-before-cleanup.png)
11. [Final Cleanup Verification](screenshots/11-final-cleanup-verification.png)