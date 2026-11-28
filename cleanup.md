# Docker Resource Cleanup

## Introduction

The final practical task in the KUZA DEV Day 1 Docker Challenge was to investigate and clean up Docker resources.

Before deleting anything, I inspected the available images and containers to understand what was running and what was taking up disk space.

## 1. Inspecting Existing Containers

I used:

```bash
sudo docker ps
```

This command showed that there were no running containers.

Next, I executed:

```bash
sudo docker ps -a
```

This displayed four stopped containers:

| Container | Image | Status |
|---|---|---|
| modest_feistel | ubuntu | Exited (0) |
| crazy_agnesi | hello-world | Exited (0) |
| reverent_pasteur | ubuntu | Exited (0) |
| keen_wilbur | hello-world | Exited (0) |

The `Exited (0)` status indicated that the container processes had completed successfully.

## 2. Inspecting Existing Images

I executed:

```bash
sudo docker images
```

The output showed two locally available images:

| Image | Content Size |
|---|---:|
| hello-world:latest | 9.49 kB |
| ubuntu:latest | 45.9 MB |

These images had been used during the practical exercises.

## 3. Removing Stopped Containers

To remove all stopped containers, I ran:

```bash
sudo docker container prune
```

Docker requested confirmation before proceeding.

After confirming, Docker successfully removed all four stopped containers.

The terminal reported:

```text
Total reclaimed space: 32.77kB
```

## 4. Verifying Container Removal

I checked the environment again:

```bash
sudo docker ps -a
```

The output showed an empty container list, confirming that all stopped containers had been removed.

## 5. Removing Unused Images

After removing the containers, I proceeded to clean up the unused images.

I executed:

```bash
sudo docker image prune -a
```

Docker requested confirmation before deleting the images.

Both the Ubuntu and Hello World images were successfully removed.

The terminal reported:

```text
Total reclaimed space: 162.8MB
```

## 6. Final Verification

To confirm that the cleanup was successful, I ran:

```bash
sudo docker ps -a
sudo docker images
```

Both commands returned empty lists.

This confirmed that there were no remaining containers or images in my local Docker environment.

## 7. Final Results

| Resource | Initial State | Final State |
|---|---:|---:|
| Running containers | 0 | 0 |
| Stopped containers | 4 | 0 |
| Docker images | 2 | 0 |
| Container cleanup | 4 removed | Completed |
| Image cleanup | 2 removed | Completed |

**Total disk space reclaimed during image cleanup: 162.8 MB.**

## Lessons Learned

This exercise helped me understand the importance of Docker resource management.

I learned that:

- Stopped containers can remain on disk after execution.
- Docker images remain available even after their containers stop.
- `docker container prune` removes stopped containers.
- `docker image prune -a` removes unused images.
- Always inspect Docker resources before deleting them.
- Verify cleanup after performing deletion operations.

## Conclusion

I successfully investigated and cleaned up my Docker environment.

This exercise improved my understanding of Docker resource management and showed me how to maintain a cleaner development environment.

**Note:** These cleanup commands should be used carefully, especially on systems where images or containers are needed by other projects.