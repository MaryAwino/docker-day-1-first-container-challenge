# Docker Commands and Practical Explanations

This document contains the Docker commands I used during the KUZA DEV Day 1 challenge and explains what each command does.

## 1. Checking Docker Installation

### Command

```bash
sudo docker --version
```

**Purpose:** Displays the installed Docker version.

**What I learned:** This command helps confirm that Docker CLI is installed and accessible from the terminal.

## 2. Running the Hello World Container

### Command

```bash
sudo docker run hello-world
```

**Purpose:** Downloads the Hello World image if it is not available locally, creates a container, and executes it.

**What I observed:** Docker displayed the message "Hello from Docker!", confirming that the installation was working correctly.

## 3. Running an Interactive Ubuntu Container

### Command

```bash
sudo docker run -it ubuntu bash
```

**Purpose:** Starts an interactive Ubuntu container and opens its Bash shell.

**Understanding the options:**

- `-i`: Keeps standard input open.
- `-t`: Allocates a terminal.
- `ubuntu`: Specifies the image.
- `bash`: Specifies the command to execute inside the container.

**What I observed:** Docker downloaded the Ubuntu image because it was not available locally, created a container, and opened a Bash shell.

## 4. Exploring the Ubuntu Environment

While inside the container, I executed the following commands.

### Check Ubuntu operating system information

```bash
cat /etc/os-release
```

This displays information about the operating system, including its name and version.

### Check the container hostname

```bash
hostname
```

This displays the hostname assigned to the container.

### Check the current working directory

```bash
pwd
```

This displays the current directory. In my exercise, the output was `/`.

### Exit the container

```bash
exit
```

This exits the interactive Bash session. The container stops when its main process finishes.

## 5. Listing Docker Images

### Command

```bash
sudo docker images
```

**Purpose:** Displays Docker images available locally.

**What I observed:** My machine contained two images:

- `hello-world:latest`
- `ubuntu:latest`

## 6. Listing Running Containers

### Command

```bash
sudo docker ps
```

**Purpose:** Lists containers that are currently running.

**What I observed:** The command returned an empty list because all my containers had stopped.

## 7. Listing All Containers

### Command

```bash
sudo docker ps -a
```

**Purpose:** Displays all containers, including running and stopped containers.

**What I observed:** I found four stopped containers:

- Two Ubuntu containers.
- Two Hello World containers.

Their status was `Exited (0)`, meaning their processes had completed successfully.

## 8. Removing Stopped Containers

### Command

```bash
sudo docker container prune
```

**Purpose:** Removes all stopped containers.

Docker requested confirmation before deleting the containers.

**What I observed:** Docker successfully removed four stopped containers.

## 9. Removing Unused Images

### Command

```bash
sudo docker image prune -a
```

**Purpose:** Removes images that are not associated with any existing container.

**What I observed:** Docker removed the Ubuntu and Hello World images and reclaimed 162.8 MB of disk space.

## 10. Verifying the Cleanup

### Commands

```bash
sudo docker ps -a
sudo docker images
```

**Purpose:** Checks whether any containers or images remain.

**What I observed:** Both commands returned empty lists, confirming that the cleanup was successful.

---

## Summary

Through these commands, I learned how to:

- Check Docker installation.
- Run containers from images.
- Download images from Docker Hub.
- Interact with a Linux container.
- Inspect images and containers.
- Identify stopped containers.
- Remove unused containers and images.
- Verify Docker resource cleanup.

**Key lesson:** Understanding Docker commands is important because they help us create, inspect, manage, and maintain containerized environments.