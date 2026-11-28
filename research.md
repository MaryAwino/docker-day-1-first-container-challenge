# Docker Research and Fundamentals

## 1. What is Docker?

Docker is a platform used to build, package, and run applications inside containers.

It allows developers to package an application together with the dependencies and configurations it needs to work.

For example, instead of installing a complete Ubuntu operating system on my Windows computer, I can use Docker to run an Ubuntu container.

This makes it easier to develop, test, and deploy applications in different environments.

## 2. What problem does Docker solve?

Docker helps solve the problem of applications behaving differently across different computers and environments.

For example, an application might work on a developer's laptop but fail on a server because of differences in software versions, dependencies, or configurations.

Docker helps prevent this by packaging the application and its dependencies into a consistent environment.

This makes applications easier to move between development, testing, and production environments.

## 3. What is the difference between an Image and a Container?

A Docker image is a template used to create containers. It contains the application, required dependencies, and instructions for running it.

A container is an instance created from a Docker image.

I understand the difference using an example:

- An image is like a recipe.
- A container is like the actual meal prepared using that recipe.

During my practical exercise, `ubuntu:latest` was the image, while running `sudo docker run -it ubuntu bash` created a container from that image.

When I typed `exit`, the container stopped, but the image remained available on my computer.

## 4. Why is Docker called containerization and not virtualization?

Docker is called containerization because it packages applications into isolated environments called containers.

Traditional virtual machines generally run separate operating systems with their own kernels on top of a hypervisor.

Docker containers share the host operating system's kernel while keeping applications and their processes isolated.

This makes containers generally more lightweight and faster to start than traditional virtual machines.

Docker still uses operating-system-level virtualization, but it works differently from traditional hardware virtualization.

## 5. Where are Docker images stored before they reach your computer?

Docker images are stored in container registries.

One popular example is Docker Hub, which is a public registry where developers can find, download, and share Docker images.

When I ran:

```bash
sudo docker run -it ubuntu bash
```

Docker checked whether the Ubuntu image was already available locally.

My terminal displayed:

```text
Unable to find image 'ubuntu:latest' locally
Pulling from library/ubuntu
Pull complete
```

This showed that Docker downloaded the Ubuntu image from Docker Hub.

After downloading it, Docker stored the image locally so it could be used to create containers.

## References

- Docker Documentation: https://docs.docker.com/
- Docker Get Started: https://docs.docker.com/get-started/
- Docker Hub: https://hub.docker.com/
- Docker Images: https://docs.docker.com/get-started/docker-concepts/the-basics/what-is-an-image/
- Docker Containers: https://docs.docker.com/get-started/docker-concepts/the-basics/what-is-a-container/

---

**Key takeaway:** Docker makes it easier to package, share, run, and manage applications consistently using containers.