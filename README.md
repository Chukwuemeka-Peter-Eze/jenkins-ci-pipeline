# Jenkins CI/CD Pipeline with Java, Maven, Docker, Nexus Repository & AWS EC2

<div align="center">

![GitHub last commit](https://img.shields.io/github/last-commit/Chukwuemeka-Peter-Eze/jenkins-cicd-pipeline?style=for-the-badge)
![GitHub repo size](https://img.shields.io/github/repo-size/Chukwuemeka-Peter-Eze/jenkins-cicd-pipeline?style=for-the-badge)
![GitHub stars](https://img.shields.io/github/stars/Chukwuemeka-Peter-Eze/jenkins-cicd-pipeline?style=for-the-badge)
![GitHub forks](https://img.shields.io/github/forks/Chukwuemeka-Peter-Eze/jenkins-cicd-pipeline?style=for-the-badge)
![License](https://img.shields.io/badge/License-MIT-green?style=for-the-badge)
![Jenkins](https://img.shields.io/badge/Jenkins-CI-red?style=for-the-badge&logo=jenkins)
![Docker](https://img.shields.io/badge/Docker-Containerization-blue?style=for-the-badge&logo=docker)
![Java](https://img.shields.io/badge/Java-17-orange?style=for-the-badge&logo=openjdk)
![Maven](https://img.shields.io/badge/Maven-Build-red?style=for-the-badge&logo=apachemaven)
![AWS](https://img.shields.io/badge/AWS-EC2-orange?style=for-the-badge&logo=amazonaws)

</div>

---

## Table of Contents

- [Project Overview](#project-overview)
- [Objectives](#objectives)
- [Solution Architecture](#solution-architecture)
- [Technology Stack](#technology-stack)
- [Prerequisites](#prerequisites)
- [AWS Infrastructure](#aws-infrastructure)
- [Clone the Repository](#clone-the-repository)
- [Jenkins Installation and Configuration](#jenkins-installation-and-configuration)
- [Source Code Management](#source-code-management)
- [Java Application and Maven Build](#java-application-and-maven-build)
- [Docker Containerization](#docker-containerization)
- [Sonatype Nexus Repository](#sonatype-nexus-repository)
- [Jenkins Pipeline Execution](#jenkins-pipeline-execution)
- [CI Pipeline Summary](#ci-pipeline-summary)
- [Project Outcome](#project-outcome)
- [Troubleshooting](#troubleshooting)
- [Important Commands Practiced](#important-commands-practiced)
- [Key Skills Demonstrated](#key-skills-demonstrated)
- [Lessons Learned](#lessons-learned)
- [Next Steps](#next-steps)
- [Repository Structure](#repository-structure)
- [Related Documentation](#related-documentation)
- [Conclusion](#conclusion)
- [Connect With Me](#connect-with-me)
- [License](#license)
- [Acknowledgements](#acknowledgements)

---

## Project Overview

This repository documents the implementation of a production-inspired **Continuous Integration (CI) pipeline** built with **Jenkins**, **Java**, **Maven**, **Docker**, **Sonatype Nexus Repository**, and **AWS EC2**.

The project demonstrates how modern DevOps teams automate software builds, package applications into Docker images, and publish those images to a private artifact repository. Rather than manually compiling code, building Docker images, and distributing artifacts, Jenkins automates the entire workflow whenever changes are made to the application's source code.

The complete environment was provisioned and configured on an **Ubuntu EC2 instance hosted on Amazon Web Services (AWS)**, providing hands-on experience with Linux administration, cloud infrastructure, CI automation, containerization, and artifact management.

This project also includes real-world troubleshooting scenarios encountered during implementation, making it a practical demonstration of the problem-solving skills expected of DevOps engineers.

---

## Objectives

- Build an end-to-end Continuous Integration (CI) pipeline using Jenkins.
- Configure Jenkins on an AWS EC2 Ubuntu server.
- Integrate Jenkins with GitHub for source code management.
- Automate Java application builds using Maven.
- Package Java applications into executable JAR files.
- Build Docker images automatically after successful compilation.
- Configure Sonatype Nexus Repository as a private Docker registry.
- Authenticate Jenkins with Nexus Repository.
- Push Docker images to a private artifact repository.
- Practice Linux system administration commands.
- Gain practical experience troubleshooting CI/CD pipeline failures.
- Produce professional documentation suitable for a DevOps portfolio.

---

## Solution Architecture

![Project Architecture](assets/images/jenkins-cicd-architecture.gif)

### CI Pipeline Workflow

```text

┌──────────────────────────────────────────────────────────────────────────────────────────────┐
│                                    DEVELOPER                                                 │
│                                                                                              │
│   Writes Java Code • Updates Jenkinsfile • Commits Changes                                   │
└──────────────────────────────────────────────────────────────────────────────────────────────┘
                                         │
                                         │ git push
                                         ▼
┌──────────────────────────────────────────────────────────────────────────────────────────────┐
│                                  GitHub Repository                                           │
│                                                                                              │
│  Java Maven Application                                                                      │
│  Jenkinsfile                                                                                 │
│  Dockerfile                                                                                  │
│  pom.xml                                                                                     │
└──────────────────────────────────────────────────────────────────────────────────────────────┘
                                         │
                                         │ Git Plugin / Poll SCM / Webhook
                                         ▼
══════════════════════════════════════════════════════════════════════════════════════════════════
                          AWS EC2 Ubuntu Instance
══════════════════════════════════════════════════════════════════════════════════════════════════

        ┌─────────────────────────────────────────────────────────────┐
        │                     Jenkins CI Server                       │
        │                                                             │
        │  Stage 1                                                    │
        │ Checkout Source Code                                        │
        │                                                             │
        │              │                                              │
        │              ▼                                              │
        │  Stage 2                                                    │
        │ Maven Build                                                 │
        │  mvn package                                                │
        │                                                             │
        │              │                                              │
        │              ▼                                              │
        │  Stage 3                                                    │
        │  Docker Build                                               │
        │  docker build                                               │
        │                                                             │
        │              │                                              │
        │              ▼                                              │
        │  Stage 4                                                    │
        │  Docker Login                                               │
        │                                                             │
        │              │                                              │
        │              ▼                                              │
        │  Stage 5                                                    │
        │  Docker Push                                                │
        └─────────────────────────────────────────────────────────────┘
                                         │
                                         │
                                         ▼
┌──────────────────────────────────────────────────────────────────────────────────────────────┐
│                         Sonatype Nexus Repository Manager                                    │
│                                                                                              │
│              Docker Hosted Repository                                                        │
│                                                                                              │
│              java-maven-app:1.1                                                              │
│                                                                                              │
│              Private Docker Registry                                                         │
└──────────────────────────────────────────────────────────────────────────────────────────────┘
                                         │
                                         │
                                         ▼
┌──────────────────────────────────────────────────────────────────────────────────────────────┐
│                              Ready for Deployment                                            │
│                                                                                              │
│      Docker Image Available for Kubernetes / Docker Host / Future CD                         │
└──────────────────────────────────────────────────────────────────────────────────────────────┘
```

This automated workflow eliminates repetitive manual tasks while ensuring every successful build produces a deployable Docker image stored in a centralized artifact repository.

---

## Technology Stack

| Technology | Purpose |
|------------|---------|
| AWS EC2 | Cloud infrastructure |
| Ubuntu Linux | Operating system |
| Git | Version control |
| GitHub | Source code repository |
| Jenkins | Continuous Integration |
| Java 17 | Application development |
| Apache Maven | Build automation |
| Docker | Containerization |
| Sonatype Nexus Repository | Docker registry and artifact repository |
| Groovy | Jenkins pipeline scripting |
| SSH | Remote server administration |

---

## Prerequisites

| Requirement | Purpose |
|-------------|---------|
| AWS Account | Provision the EC2 instance |
| SSH Key Pair (.pem) | Connect to the EC2 instance |
| Git | Clone the repository |
| GitHub Account | Host the source code Jenkins pulls from |
| Web Browser | Access Jenkins and Nexus web interfaces |
| Terminal | Execute Linux, Docker, and Maven commands |
| Basic Java/Maven familiarity | Understand the application being built |

The EC2 instance itself hosts Jenkins, Docker, Nexus, the JDK, and Maven, no local installation of these is required beyond what's listed above.

---

## AWS Infrastructure

The entire CI environment was deployed and managed on an **Ubuntu EC2 instance** hosted on **Amazon Web Services (AWS)**. Using a cloud-based environment simulated a real-world DevOps infrastructure where build servers, artifact repositories, and automation tools run on virtual machines instead of local systems.

The EC2 instance hosted: the Jenkins automation server, Docker Engine, Sonatype Nexus Repository, the Java Development Kit (JDK), Apache Maven, and Git.

### Amazon EC2 Instance

The Jenkins server was provisioned on an Ubuntu EC2 instance responsible for hosting Jenkins, running Docker, building Java applications, managing Docker images, hosting Nexus Repository, and executing CI jobs.

![AWS EC2 Dashboard](assets/images/aws-ec2-dashboard.png)

### Security Group Configuration

| Port | Service |
|------|---------|
| 22 | SSH |
| 8080 | Jenkins |
| 8081 | Nexus Repository UI |
| 8083 | Docker Hosted Registry |

![AWS Security Group](assets/images/aws-security-group.png)

### SSH Connection

```bash
ssh -i my-key.pem ubuntu@<EC2-PUBLIC-IP>
```

![SSH Connection](assets/images/aws-ssh-terminal.png)

---

## Clone the Repository

On the EC2 instance (or locally, to review the project first):

```bash
git clone https://github.com/Chukwuemeka-Peter-Eze/jenkins-cicd-pipeline.git
cd jenkins-cicd-pipeline
```

---

## Jenkins Installation and Configuration

Jenkins served as the automation engine responsible for orchestrating the CI workflow. After launching the EC2 instance, Jenkins was installed, configured, and secured before creating the pipeline: installing Java, installing Jenkins, starting and enabling the service, accessing Jenkins from a browser, unlocking it, and installing the recommended plugins.

![Jenkins Dashboard](assets/images/jenkins-dashboard.png)

### Jenkins Plugins

| Plugin | Purpose |
|---------|----------|
| Git Plugin | Clone GitHub repositories |
| Pipeline Plugin | Pipeline as Code |
| Credentials Plugin | Secure credential management |
| Maven Integration | Maven build support |
| Docker Pipeline | Docker automation |

![Installed Plugins](assets/images/jenkins-plugins.png)

### Global Tool Configuration

Jenkins was configured with the required development tools, JDK, Maven, and Git, so it can automatically invoke the correct versions during pipeline execution.

![Global Tool Configuration](assets/images/jenkins-global-tools.png)

### Jenkins Credentials

Credentials were stored inside Jenkins instead of hardcoding usernames and passwords: GitHub credentials and Nexus Repository credentials. This improves security while keeping the pipeline reusable and maintainable.

![Jenkins Credentials](assets/images/jenkins-credentials.png)

### Jenkins Job Configuration

A Pipeline Job was created to pull source code from GitHub, execute the Maven build, build the Docker image, authenticate with Nexus Repository, and push the Docker image.

![Jenkins Job](assets/images/jenkins-job-configuration.png)

### Jenkinsfile

The project uses **Pipeline as Code**, where the entire CI process is defined inside a `Jenkinsfile`, making the build process version-controlled, repeatable, and easy to maintain. Typical stages: Checkout, Build, Package, Docker Build, Docker Login, Docker Push.

![Jenkinsfile](assets/images/jenkinsfile.png)

---

## Source Code Management

The application source code is hosted on GitHub and serves as the single source of truth for the Jenkins pipeline. Every pipeline execution begins by cloning the latest version of the repository before starting the build process, ensuring reproducibility, collaboration, and traceability of all project changes.

### GitHub Repository

Key files: `Jenkinsfile`, `Dockerfile`, `pom.xml`, Java source code, and this documentation.

![GitHub Repository](assets/images/github-repository.png)

### Commit History

![GitHub Commit History](assets/images/github-commit-history.png)

---

## Java Application and Maven Build

The sample application is a Java application managed with Apache Maven. Jenkins automatically compiles and packages it into an executable JAR file before creating the Docker image.

![Java Project](assets/images/java-project-structure.png)

### Maven Build Lifecycle

| Phase | Description |
|--------|-------------|
| validate | Validates the project structure |
| compile | Compiles Java source code |
| test | Executes unit tests |
| package | Packages the application into a JAR |

```bash
mvn package
```

A successful build produces `BUILD SUCCESS` and generates the packaged application inside the `target/` directory.

![Maven Build](assets/images/maven-package-success.png)
![Target Directory](assets/images/maven-target-folder.png)

---

## Docker Containerization

Once Maven successfully packages the application, Docker builds a lightweight container image that can be deployed consistently across environments, ensuring the application runs with the same dependencies regardless of where it's deployed.

### Docker Build Process

Built automatically by Jenkins using the project's Dockerfile:

```bash
docker build -t java-maven-app:1.1 .
```

![Dockerfile](assets/images/dockerfile.png)
![Docker Build](assets/images/docker-build.png)

### Docker Image Verification

```bash
docker images
```

![Docker Images](assets/images/docker-images.png)

### Running and Inspecting Containers

```bash
docker ps
docker inspect nexus
docker logs <container-id>
docker exec -it <container-id> sh
```

During this project, Docker was used to run Sonatype Nexus Repository and supporting application containers. These inspection commands were essential during troubleshooting.

![Running Containers](assets/images/docker-ps.png)
![Docker Logs](assets/images/docker-logs.png)
![Docker Inspect](assets/images/docker-inspect.png)

### Docker Image Tagging

Before publishing to Nexus, the image was tagged using the repository endpoint:

```bash
docker tag java-maven-app:1.1 <EC2-PUBLIC-IP>:8083/java-maven-app:1.1
```

Proper tagging ensures Docker knows the destination registry during publication.

![Tagged Docker Image](assets/images/docker-tagged-image.png)

---

## Sonatype Nexus Repository

To simulate an enterprise-grade artifact management workflow, **Sonatype Nexus Repository** was deployed on the AWS EC2 instance and configured as a **private Docker registry**. Instead of pushing images to Docker Hub, the CI pipeline publishes to a private Nexus Docker Hosted Repository, improving security, giving greater control over artifacts, and mirroring how many organizations manage internal container images.

Nexus was deployed as a container, with persistent storage and both the web interface and Docker registry connector exposed:

```bash
docker run -d \
--name nexus \
-p 8081:8081 \
-p 8083:8083 \
-v nexus-data:/nexus-data \
sonatype/nexus3
```

Port `8081` serves the Nexus web interface, and `8083` is the Docker registry connector used for image push and pull operations, matching the Security Group rules configured earlier.

### Why Nexus Repository?

- Centralized artifact management
- Private Docker registry
- Secure image storage
- Version control for artifacts
- Integration with CI/CD pipelines
- Faster deployments using internal repositories
- Reduced dependency on public registries

![Nexus Login](assets/images/nexus-login.png)
![Nexus Dashboard](assets/images/nexus-dashboard.png)

### Docker Hosted Repository

A Docker Hosted Repository was created to store application images generated by Jenkins.

![Docker Hosted Repository](assets/images/nexus-docker-hosted.png)
![Repository Configuration](assets/images/nexus-repository-settings.png)

### Authenticating with Nexus

Before Jenkins can push Docker images, Docker must authenticate against the private registry:

```bash
docker login <EC2-PUBLIC-IP>:8083
```

Jenkins retrieves the Docker registry credentials securely from the Jenkins Credentials Store, preventing usernames and passwords from being hardcoded into the pipeline.

![Docker Login](assets/images/docker-login-success.png)

### Publishing Docker Images

```bash
docker push <EC2-PUBLIC-IP>:8083/java-maven-app:1.1
```

This completes the build stage by storing the deployable application image inside Nexus Repository.

![Docker Push](assets/images/docker-push.png)
![Uploaded Docker Image](assets/images/nexus-uploaded-image.png)

---

## Jenkins Pipeline Execution

The entire software delivery process is automated using a Jenkins Pipeline. Each stage executes sequentially, ensuring only successful builds progress to the next phase.

**Pipeline stages:**
1. Checkout source code
2. Build the Java application
3. Package the application with Maven
4. Build the Docker image
5. Authenticate with Nexus Repository
6. Push the Docker image
7. Complete the build successfully

![Pipeline Overview](assets/images/jenkins-pipeline-overview.png)

Jenkins records every build, making it easy to review previous executions, identify failures, and monitor pipeline health.

![Build History](assets/images/jenkins-build-history.png)

The Console Output provides detailed logs for every stage and serves as the primary troubleshooting resource during failed builds.

![Console Output](assets/images/jenkins-console-output.png)

A successful run, from source code checkout to Docker image publication:

![Successful Pipeline](assets/images/pipeline-success.png)

---

## CI Pipeline Summary

```text
Developer
     │
     ▼
Git Push
     │
     ▼
GitHub Repository
     │
     ▼
Jenkins Pipeline
     │
     ▼
Checkout Source Code
     │
     ▼
Compile Java Application
     │
     ▼
Maven Package
     │
     ▼
Docker Build
     │
     ▼
Docker Login
     │
     ▼
Docker Push
     │
     ▼
Sonatype Nexus Repository
     │
     ▼
Docker Image Available for Deployment
```

---

## Project Outcome

- Configured Jenkins on an AWS EC2 Ubuntu instance.
- Integrated Jenkins with GitHub for automated source code retrieval.
- Automated Java application builds using Apache Maven.
- Containerized the application using Docker.
- Configured Sonatype Nexus Repository as a private Docker registry.
- Authenticated Docker with Nexus using Jenkins Credentials.
- Published Docker images to a private registry.
- Diagnosed and resolved multiple real-world CI pipeline failures.
- Documented the complete implementation for future reference and portfolio demonstration.

---

## Troubleshooting

Real-world challenges encountered during implementation, each required systematic investigation, log analysis, and iterative testing before arriving at a working solution. These experiences significantly improved my understanding of Jenkins, Docker, Linux, AWS networking, and Nexus Repository.

### Issue 1: Docker Permission Denied

**Error**
```text
permission denied while trying to connect to the Docker daemon socket
```
**Root cause:** the current user didn't have permission to communicate with the Docker daemon.

**Resolution:** run Docker commands with elevated privileges (`sudo docker <command>`), or add the Jenkins user to the Docker group:
```bash
sudo usermod -aG docker jenkins
sudo systemctl restart jenkins
```
<!--
![Docker Permission Denied](assets/images/docker-permission-denied.png)
-->
### Issue 2: `/bin/bash` Not Found

**Error**
```text
OCI runtime exec failed:
exec: "/bin/bash": no such file or directory
```
**Root cause:** the Nexus container is based on Alpine Linux and doesn't include Bash.

**Resolution:** connect using the default shell instead:
```bash
docker exec -it <container-id> sh
```
<!--
![Docker Shell Error](assets/images/docker-bash-error.png)
-->
### Issue 3: Vim Could Not Save File

**Error**
```text
E45: 'readonly' option is set
```
**Root cause:** the file was opened without write permission.

**Resolution:** reopen with sudo (`sudo vim filename`), or write out with `:w !sudo tee %`.
<!--
![Vim Error](assets/images/vim-readonly-error.png)
-->
### Issue 4: Docker Login Timeout

**Error**
```text
Client.Timeout exceeded while awaiting headers
```
**Root cause:** the Docker Registry endpoint was unreachable due to networking or port configuration.

**Resolution:** verified the Nexus container status, confirmed the Docker Registry connector configuration, checked AWS Security Groups, and verified the Docker port mapping.
<!--
![Docker Login Timeout](assets/images/docker-login-timeout.png)
-->
### Issue 5: 404 Not Found

**Error**
```text
404 Not Found
```
**Root cause:** Docker was authenticating against the wrong endpoint or an incorrect port.

**Resolution:** configured the Docker Hosted Repository correctly and used the appropriate Docker connector port.
<!--
![404 Error](assets/images/docker-404-error.png)
-->
### Issue 6: Connection Refused

**Error**
```text
dial tcp ... connect: connection refused
```
**Root cause:** the Docker Registry connector wasn't listening on the expected port.

**Resolution:** verified Nexus configuration, confirmed the connector port, restarted the Nexus container, and validated port mapping:
```bash
sudo ss -tlnp
```
<!--
![Connection Refused](assets/images/docker-connection-refused.png)
-->
### Issue 7: 401 Unauthorized

**Error**
```text
401 Unauthorized
```
**Root cause:** incorrect Docker Registry credentials.

**Resolution:** used the built-in Nexus administrator account, with the correct username and password stored securely in Jenkins Credentials.
<!--
![401 Unauthorized](assets/images/docker-401-unauthorized.png)
-->
---

## Important Commands Practiced

**Git**
```bash
git clone
git add .
git commit -m "message"
git push origin main
git pull origin main
```

**Maven**
```bash
mvn clean
mvn compile
mvn test
mvn package
```

**Docker**
```bash
docker build
docker images
docker ps
docker ps -a
docker logs
docker exec
docker inspect
docker login
docker push
docker tag
docker stop
docker start
```

**Linux**
```bash
sudo systemctl status jenkins
sudo systemctl restart jenkins
sudo ss -tlnp
sudo netstat -tlnp
chmod
chown
vim
cat
ls
pwd
cd
```

---

## Key Skills Demonstrated

**Cloud**
- AWS EC2
- Security Groups
- SSH

**DevOps**
- Jenkins
- Docker
- Maven
- Nexus Repository
- CI pipelines

**Linux**
- User management
- File permissions
- Networking
- Services
- Process management

**Version Control**
- Git
- GitHub

**Documentation**
- Markdown
- Technical writing
- Architecture documentation
- Troubleshooting documentation

---

## Lessons Learned

- Automation improves consistency and reduces manual effort.
- Logs are the first place to investigate pipeline failures.
- Small configuration mistakes can prevent an entire CI pipeline from succeeding.
- Linux fundamentals are essential for DevOps engineering.
- Secure credential management is critical for production pipelines.
- Documentation is as valuable as implementation.
- Troubleshooting is a core DevOps skill, and it often requires patience, observation, and iterative testing.

---

## Next Steps

- Implement Continuous Deployment (CD) after the CI pipeline.
- Deploy the Docker image to Kubernetes.
- Integrate SonarQube for code quality analysis.
- Add automated unit and integration testing.
- Integrate Trivy for container image vulnerability scanning.
- Configure email and Slack notifications.
- Store secrets using HashiCorp Vault or AWS Secrets Manager.
- Deploy the application using Helm charts.
- Introduce Infrastructure as Code with Terraform.

---

## Repository Structure

```text
jenkins-cicd-pipeline/
│
├── Jenkinsfile
├── Dockerfile
├── pom.xml
├── README.md
├── LICENSE
├── .gitignore
│
├── src/
│   ├── main/
│   └── test/
│
├── docs/
│   ├── setup.md
│   ├── commands.md
│   ├── troubleshooting.md
│   ├── lessons-learned.md
│   ├── project-structure.md
│   └── video-script.md
│
└── assets/
    └── images/
```

---

## Related Documentation

- `docs/setup.md`
- `docs/commands.md`
- `docs/troubleshooting.md`
- `docs/lessons-learned.md`
- `docs/project-structure.md`
- `docs/video-script.md`

---

## Conclusion

This project demonstrates a complete, production-inspired CI pipeline: source code managed on GitHub, builds automated with Jenkins and Maven, applications containerized with Docker, and artifacts published to a private Nexus registry, all running on infrastructure provisioned on AWS EC2.

Beyond the pipeline itself, the real-world troubleshooting encountered along the way, permission errors, timeouts, authentication failures, reinforced that DevOps work is as much about diagnosing failures methodically as it is about building the happy path. This project sets up naturally for the next step: adding Continuous Deployment on top of this CI foundation.

---

## Connect With Me

**Chukwuemeka Peter Eze**
Cloud Security & DevOps Engineer

**GitHub:** https://github.com/Chukwuemeka-Peter-Eze
**LinkedIn:** https://www.linkedin.com/in/chukwuemekapetereze/

If you found this project useful, consider giving it a star to support my learning journey.

---

## License

This project is licensed under the MIT License. See the `LICENSE` file for details.

---

## Acknowledgements

Thanks to the open-source community and the creators of the technologies used in this project: Jenkins, Apache Maven, Docker, Sonatype Nexus Repository, Git, GitHub, and Amazon Web Services (AWS). Their tools and documentation made this hands-on learning experience possible.