# Setup Guide

Step-by-step instructions for provisioning the Jenkins Continuous Integration environment on an AWS EC2 Ubuntu server.

---

## Table of Contents

- [Project Overview](#project-overview)
- [Environment Specifications](#environment-specifications)
- [Architecture](#architecture)
- [Step 1: Launch an AWS EC2 Instance](#step-1-launch-an-aws-ec2-instance)
- [Step 2: Update the Server](#step-2-update-the-server)
- [Step 3: Install Git](#step-3-install-git)
- [Step 4: Install Java](#step-4-install-java)
- [Step 5: Install Maven](#step-5-install-maven)
- [Step 6: Install Docker](#step-6-install-docker)
- [Step 7: Configure Docker Permissions](#step-7-configure-docker-permissions)
- [Step 8: Install Jenkins](#step-8-install-jenkins)
- [Step 9: Install Required Jenkins Plugins](#step-9-install-required-jenkins-plugins)
- [Step 10: Configure Global Tools](#step-10-configure-global-tools)
- [Step 11: Configure GitHub Credentials](#step-11-configure-github-credentials)
- [Step 12: Clone the Repository](#step-12-clone-the-repository)
- [Step 13: Run Sonatype Nexus Repository](#step-13-run-sonatype-nexus-repository)
- [Step 14: Configure Nexus](#step-14-configure-nexus)
- [Step 15: Configure Docker for the Registry](#step-15-configure-docker-for-the-registry)
- [Step 16: Create a Jenkins Job](#step-16-create-a-jenkins-job)
- [Step 17: Execute the Pipeline](#step-17-execute-the-pipeline)
- [Verification Checklist](#verification-checklist)

---

## Project Overview

This guide walks through building the complete environment used in this project. By the end, you'll have Ubuntu Server on AWS EC2 with Java, Maven, Git, Docker, and Jenkins installed, Sonatype Nexus Repository running in Docker, Jenkins connected to GitHub, Docker, and Nexus, and a fully functioning Continuous Integration pipeline.

---

## Environment Specifications

| Component | Version |
|------------|----------|
| Cloud Provider | AWS |
| Operating System | Ubuntu Server |
| Jenkins | Latest LTS |
| Java | JDK 17 |
| Maven | 3.x |
| Docker | Latest stable |
| Nexus Repository | Sonatype Nexus 3 |
| Git | Latest stable |

---

## Architecture

```text
AWS EC2
├── Ubuntu Server
├── Git
├── Java
├── Maven
├── Docker
├── Jenkins
└── Nexus Repository
```

---

## Step 1: Launch an AWS EC2 Instance

| Setting | Value |
|----------|-------|
| AMI | Ubuntu Server LTS |
| Instance Type | t2.medium (or higher if resources allow) |
| Storage | 20 GB or more |
| Security Group | Allow required ports (SSH, Jenkins, Nexus) |

```bash
ssh -i your-key.pem ubuntu@<EC2-PUBLIC-IP>
```

---

## Step 2: Update the Server

```bash
sudo apt update
sudo apt upgrade -y
cat /etc/os-release
```

---

## Step 3: Install Git

```bash
sudo apt install git -y
git --version
```

---

## Step 4: Install Java

```bash
sudo apt install openjdk-17-jdk -y
java -version
```

---

## Step 5: Install Maven

```bash
sudo apt install maven -y
mvn -version
```

---

## Step 6: Install Docker

```bash
sudo apt install docker.io -y
sudo systemctl enable docker
sudo systemctl start docker
sudo systemctl status docker
```

---

## Step 7: Configure Docker Permissions

To run Docker commands without `sudo`, add your user to the Docker group:

```bash
sudo usermod -aG docker $USER
```

Apply the new group membership by logging out and back in, or starting a new session. Verify:

```bash
docker ps
```

If you get a "permission denied" error, make sure your group membership has actually taken effect before proceeding.

---

## Step 8: Install Jenkins

Add the Jenkins repository and install the Jenkins package following the official installation instructions, then:

```bash
sudo systemctl enable jenkins
sudo systemctl start jenkins
sudo systemctl status jenkins
```

Open Jenkins in your browser:

```text
http://<EC2-PUBLIC-IP>:8080
```

Complete the initial setup wizard and install the recommended plugins.

---

## Step 9: Install Required Jenkins Plugins

- Git
- GitHub
- Pipeline
- Pipeline Utility Steps
- Docker Pipeline
- Credentials
- Maven Integration

Restart Jenkins if prompted after installation.

---

## Step 10: Configure Global Tools

Navigate to **Manage Jenkins → Tools** and configure Git, JDK, and Maven. Use meaningful tool names that match those referenced in your Jenkins jobs or pipelines.

---

## Step 11: Configure GitHub Credentials

Navigate to **Manage Jenkins → Credentials** and add the appropriate credential type (username/password or a personal access token, depending on your setup). Assign a clear **Credential ID** so it can be referenced by Jenkins jobs.

---

## Step 12: Clone the Repository

```bash
git clone https://github.com/Chukwuemeka-Peter-Eze/jenkins-cicd-pipeline.git
cd jenkins-cicd-pipeline
```

---

## Step 13: Run Sonatype Nexus Repository

```bash
docker volume create nexus-data

docker run -d \
  --name nexus \
  -p 8081:8081 \
  -p 8083:8083 \
  -v nexus-data:/nexus-data \
  sonatype/nexus3

docker ps
```

Wait for Nexus to complete its initial startup before logging in.

---

## Step 14: Configure Nexus

- Sign in using the administrator account.
- Change the default password.
- Create the required Docker Hosted Repository.
- Configure the repository settings to match your pipeline.

Document the repository name and endpoint, you'll need both when Jenkins publishes images.

---

## Step 15: Configure Docker for the Registry

If your Nexus registry uses HTTP rather than HTTPS (common in a local or single-EC2-instance setup like this one), Docker will refuse to push or pull against it by default. You need to explicitly tell Docker to trust that registry.

Edit (or create) `/etc/docker/daemon.json` on the EC2 instance:

```bash
sudo vim /etc/docker/daemon.json
```

Add the registry as an insecure registry:

```json
{
  "insecure-registries": ["<EC2-PUBLIC-IP>:8083"]
}
```

Restart Docker for the change to take effect:

```bash
sudo systemctl restart docker
```

Verify connectivity before continuing:

```bash
curl http://<EC2-PUBLIC-IP>:8083/v2/
```

A response (rather than a connection error) confirms Docker can reach the registry. This step is the most common source of `docker login` timeouts and `connection refused` errors, if authentication fails later, this is the first place to double-check.

---

## Step 16: Create a Jenkins Job

Create either a Freestyle Project or a Pipeline Project, and configure Source Code Management (GitHub), build triggers (optional), build steps, credentials, and the pipeline definition (for Pipeline jobs).

---

## Step 17: Execute the Pipeline

Run the job. A successful execution should retrieve the latest source code, execute the Maven build, package the application, build the Docker image, authenticate with the Docker registry, and publish the image to Nexus.

Review the Jenkins console output to verify each stage.

---

## Verification Checklist

- AWS EC2 instance is running.
- Jenkins is accessible.
- Git, Java, and Maven are installed.
- Docker is installed and operational.
- Docker is configured to trust the Nexus registry (if using HTTP).
- Nexus container is running.
- Jenkins credentials are configured.
- GitHub repository is reachable.
- Maven build completes successfully.
- Docker image builds successfully.
- Image is available in the Nexus repository.