# Day 1: Saying Hello to My First Docker Container 🐳

*My hands-on introduction to Docker and containerization through the KUZA DEV Day 1 Challenge.*

## Introduction

As part of my DevOps learning journey, I recently completed Day 1 of the KUZA DEV Docker Challenge.

The challenge introduced me to Docker through practical exercises rather than just theory. I got to explore Docker commands, run containers, investigate images, interact with an Ubuntu environment and finally clean up the resources I had created.

Here is a breakdown of my experience and some of the lessons I picked up along the way.

## 1. Understanding Docker

Docker is a platform that allows developers to package applications and their dependencies into containers.

One of the problems it solves is the familiar situation where an application works on one computer but fails on another because of differences in configurations, dependencies or software versions.

Docker helps make application environments more consistent across development, testing and production.

## 2. Running My First Container

I started with the famous Hello World container:

```bash
sudo docker run hello-world
```

And there it was:

```text
Hello from Docker!
```

This confirmed that Docker was working correctly.

I also learned something interesting: Docker checks whether an image exists locally before downloading it from a registry.

## 3. Exploring an Ubuntu Container

Next, I wanted to explore an actual Linux environment inside a container.

I executed:

```bash
sudo docker run -it ubuntu bash
```

This opened an interactive Bash shell inside an Ubuntu container.

I explored the environment using:

```bash
cat /etc/os-release
hostname
pwd
```

I discovered that the container was running Ubuntu 26.04.1 LTS.

I also checked its hostname and current working directory.

When I was done exploring, I typed:

```bash
exit
```

This ended the interactive session and stopped the container.

It was interesting to see how I could access an Ubuntu environment without installing Ubuntu as my computer's main operating system.

## 4. Understanding Images and Containers

One important concept I learned was the difference between an image and a container.

A Docker image is a template used to create containers, while a container is an instance created from that image.

I like to think of an image as a recipe and a container as the actual meal prepared using that recipe.

During my practical exercise, I discovered that Docker did not initially have the Ubuntu image locally.

The terminal displayed:

```text
Unable to find image 'ubuntu:latest' locally
Pulling from library/ubuntu
Pull complete
```

Docker downloaded the image from Docker Hub and stored it locally.

## 5. Investigating My Docker Environment

The next task was to investigate what was available on my machine.

I used the following commands:

**List Docker images:**

```bash
sudo docker images
```

**List running containers:**

```bash
sudo docker ps
```

**List all containers, including stopped ones:**

```bash
sudo docker ps -a
```

My investigation revealed:

- Two Docker images: Ubuntu and Hello World.
- Zero running containers.
- Four stopped containers.

The stopped containers showed `Exited (0)`, meaning their processes had completed successfully.

This helped me understand that stopping a container does not automatically remove it.

## 6. Cleaning Up My Docker Environment

The final task was resource cleanup.

First, I removed all stopped containers:

```bash
sudo docker container prune
```

Docker requested confirmation before deleting the containers.

Four containers were successfully removed.

Next, I removed unused images:

```bash
sudo docker image prune -a
```

This removed the Ubuntu and Hello World images.

The terminal reported:

```text
Total reclaimed space: 162.8MB
```

Finally, I verified the cleanup:

```bash
sudo docker ps -a
sudo docker images
```

Both commands returned empty lists.

My Docker environment was now clean!

## 7. What I Learned

This challenge helped me understand several important Docker concepts:

- Docker makes application environments more consistent and portable.
- Images are templates, while containers are instances created from them.
- Docker Hub provides a registry for storing and sharing images.
- Containers provide isolated environments while sharing the host kernel.
- Docker CLI commands help manage images and containers.
- Resource cleanup is an important part of maintaining a development environment.

## What's Next?

This was my first practical introduction to Docker, and it gave me a better understanding of how containerization works.

My next learning goals are to explore Dockerfiles, build custom images, understand Docker volumes and networks, and eventually learn how containers fit into CI/CD pipelines and cloud deployments.

One step at a time, one container at a time! 🐳

---

**Learning in public as I continue my journey towards becoming a DevOps Engineer.**

#Docker #DevOps #Containerization #Linux #CloudComputing #KUZADEV