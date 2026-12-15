
# Lab 02: Docker Images, Containers and Lifecycle

## Objective
Understand Docker images, container creation, execution, inspection, stopping and restarting.

## Environment
- Windows
- Ubuntu 22.04 LTS (WSL2)
- Docker Desktop
- Docker Engine 29.10.1

## Practical Exercises

### 1. Inspect Docker Images
Command:
`docker images`

Purpose: List locally available Docker images.

### 2. Inspect Containers
Commands:
- `docker ps`
- `docker ps -a`

Purpose: List running containers and all containers, including stopped ones.

### 3. Run an Interactive Ubuntu Container
Command:
`docker run -it --name my-ubuntu ubuntu:22.04 bash`

Observations:
- Docker downloaded the Ubuntu image when it was not available locally.
- A container was created and started.
- An interactive Bash session opened inside the container.
- The container ran Ubuntu 22.04.5 LTS.

### 4. Explore the Container Filesystem
Commands:
- `cat /etc/os-release`
- `ls /`
- `df -h`
- `pwd`

Observations:
- Identified the Ubuntu release.
- Explored the root filesystem directories.
- Inspected filesystem capacity and usage.
- Confirmed the initial working directory was `/`.

### 5. Inspect Container Lifecycle
Commands:
- `exit`
- `docker ps -a`
- `docker start -ai my-ubuntu`

Observations:
- Exiting the interactive shell stopped the container.
- The container remained available in Docker.
- Restarting it reconnected to the existing container.

### 6. Verify Filesystem Persistence
Inside the container:

`echo "Docker persistence test" > /tmp/persistence-test.txt`

After stopping and restarting the container:

`cat /tmp/persistence-test.txt`

Observed output:

`Docker persistence test`

Result: The file remained available after the container was stopped and restarted.

## Key Concepts Learned
- Docker images and containers
- Interactive container execution
- Container lifecycle
- Container filesystem
- Writable container layer
- Container restart and persistence
- Docker host versus container environment

## Important Observation
A stopped container retains its writable filesystem. Removing the container deletes its writable layer. Persistent application data should be stored using Docker volumes or bind mounts.

## Outcome
Successfully created, explored, stopped, restarted and inspected an interactive Ubuntu container. Verified filesystem persistence across container restarts.
