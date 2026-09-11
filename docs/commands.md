# Jenkins CI/CD Pipeline Command Reference

A comprehensive reference of the commands used throughout this Jenkins CI/CD project: Linux, Git, Docker, Maven, Jenkins, and Nexus commands used while building the pipeline on an AWS EC2 Ubuntu server, grouped by technology.

---

## Table of Contents

1. [Linux Commands](#linux-commands)
2. [Git Commands](#git-commands)
3. [Java Commands](#java-commands)
4. [Maven Commands](#maven-commands)
5. [Docker Commands](#docker-commands)
6. [Jenkins Commands](#jenkins-commands)
7. [Nexus Commands](#nexus-commands)
8. [Networking Commands](#networking-commands)
9. [Troubleshooting Commands](#troubleshooting-commands)

---

## Linux Commands

```bash
pwd                     # Display current directory
ls                      # List files
ls -la                  # Detailed list: hidden files, permissions, ownership, size
cd directory-name       # Change directory
mkdir directory-name    # Create a directory
touch filename          # Create an empty file
cat filename             # View file contents
```

```bash
rm -rf directory-name
```
Deletes a directory and everything inside it. **Use with caution**, this permanently removes files.

```bash
vim filename
```
Opens a file in Vim. Useful commands: `i` (insert mode), `Esc` (exit insert mode), `:w` (save), `:q` (quit), `:wq` (save and quit), `:q!` (quit without saving).

---

## Git Commands

```bash
git clone <repository-url>       # Download a remote repository
git status                        # Show tracked, modified, and untracked files
git add .                         # Stage all modified files
git commit -m "message"           # Snapshot the staged changes
git push origin main              # Push commits to the remote
git pull origin main              # Pull remote changes into the local repo
git log                           # View commit history
```

---

## Java Commands

```bash
java -version      # Installed Java runtime version
javac -version      # Installed Java compiler version
```

---

## Maven Commands

```bash
mvn -version    # Maven version information
mvn clean       # Remove the target directory from previous builds
mvn package     # Compile, run tests (if any), and package into a JAR
mvn install     # Build and install the artifact into the local Maven repository
```

---

## Docker Commands

```bash
docker --version                        # Installed Docker version
docker ps                                # Running containers
docker ps -a                             # All containers, running or stopped
docker images                            # Locally available images
docker pull image-name                   # Download an image from a registry
docker build -t image-name:tag .         # Build an image from a Dockerfile
docker run image-name                    # Start a container from an image
docker run -d image-name                 # Run in detached mode
docker run -d -p 8081:8081 image-name    # Run with a port mapping
docker run --name nexus image-name       # Assign a custom container name
docker logs container-name               # View container logs
docker logs -f container-name            # Follow logs in real time
docker stop container-name               # Stop a running container
docker start container-name              # Start an existing container
docker rm container-name                 # Remove a stopped container
docker rmi image-name                    # Remove an image
docker login registry-url                # Authenticate with a registry
docker push registry/image:tag           # Upload an image to a registry
```

```bash
docker exec -it container-name sh
```
Opens a shell inside a running container. **Note:** some containers in this project (Alpine-based) don't include `/bin/bash`, so `sh` was used instead.

---

## Jenkins Commands

Jenkins is managed mainly through its web interface, but these are useful directly on the server:

```bash
sudo systemctl status jenkins      # Check status
sudo systemctl start jenkins        # Start
sudo systemctl stop jenkins         # Stop
sudo systemctl restart jenkins      # Restart
sudo systemctl enable jenkins       # Enable at boot
sudo journalctl -u jenkins          # View logs
```

---

## Nexus Commands

```bash
docker run -d \
--name nexus \
-p 8081:8081 \
-p 8083:8083 \
-v nexus-data:/nexus-data \
sonatype/nexus3
```
Starts the Nexus Repository container with persistent storage, exposing both the web interface (8081) and the Docker registry connector (8083).

```bash
docker ps            # Confirm the Nexus container is running
docker logs nexus    # View Nexus startup and runtime logs
```

---

## Networking Commands

```bash
sudo ss -tlnp                    # List active listening TCP ports and processes
sudo ss -tlnp | grep 8083        # Check whether a specific port is listening
ip addr                          # Display network interface information
```

---

## Troubleshooting Commands

```bash
groups                              # Check the current user's group memberships
sudo systemctl status docker        # Verify the Docker daemon is running
docker inspect container-name       # Detailed container configuration (JSON)
curl http://<registry-host>:8083/v2/  # Check whether the Docker Registry endpoint is reachable
```

---

## Summary

These commands formed the foundation of the Jenkins CI pipeline implementation. Understanding not just **how** to run them but **why** they're used is essential for troubleshooting, automation, and day-to-day DevOps work.

For issues encountered while using these commands, see [`troubleshooting.md`](./troubleshooting.md).