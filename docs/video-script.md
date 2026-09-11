# Project Demonstration Video Script

**Project:** Building a Jenkins Continuous Integration (CI) Pipeline with Java, Maven, Docker, Nexus Repository, and AWS EC2

**Target Duration:** 8-9 Minutes

**Audience**

- Recruiters
- Hiring Managers
- DevOps Engineers
- Platform Engineers
- Cloud Engineers
- Software Engineers
- Technical Interviewers

---

## Video Objective

The purpose of this video is to demonstrate a complete Jenkins CI pipeline: automating a Java Maven build, packaging the application into a Docker image, and publishing that image to a private Docker registry hosted on Sonatype Nexus Repository, all running on an AWS EC2 Ubuntu server. The walkthrough also covers real troubleshooting encountered along the way.

---

## Scene 1: Introduction (45 seconds)

**Screen:** Open the GitHub repository homepage.

**Narration**

> Hello everyone. My name is Chukwuemeka Peter Eze, and in this project I'll walk through how I built a complete Jenkins Continuous Integration pipeline for a Java Maven application.

> The entire project runs on an AWS EC2 Ubuntu server using Jenkins, GitHub, Java, Maven, Docker, Sonatype Nexus Repository, and Linux.

> The goal was to automate the software build process, package the application into a Docker image, and publish that image to a private Docker registry hosted on Nexus Repository.

---

## Scene 2: Project Architecture (60 seconds)

**Screen:** Display the architecture diagram.

**Narration**

> Before the implementation, here's the overall architecture. The workflow starts when source code is stored in GitHub. Jenkins connects to GitHub and checks out the latest version of the application.

> After retrieving the code, Jenkins runs a Maven build to compile and package the application into a JAR file. Once that succeeds, Docker creates a container image using the generated JAR.

> The pipeline then authenticates with a Docker Hosted Repository in Nexus and pushes the image there, a repeatable, automated build process that runs whenever the application changes.

---

## Scene 3: AWS Infrastructure (45 seconds)

**Screen:** Show the AWS EC2 console and security group configuration.

**Narration**

> Everything runs on an Ubuntu EC2 instance hosted on AWS. The instance hosts Jenkins, Docker, Nexus Repository, Java, and Maven.

> I configured the security group rules to allow access to SSH, Jenkins, the Nexus web interface, and the Docker Registry endpoint, an environment that closely resembles real-world development infrastructure.

---

## Scene 4: GitHub Repository (30 seconds)

**Screen:** Show the GitHub repository.

**Narration**

> The repository contains both the application source code and all supporting documentation: the Jenkinsfile, Dockerfile, pom.xml, and project docs including a troubleshooting guide and command reference. Keeping both the application and pipeline configuration under version control makes the project easier to maintain and reproduce.

---

## Scene 5: Jenkins Pipeline (60 seconds)

**Screen:** Show the Jenkins dashboard and job configuration.

**Narration**

> Inside Jenkins, I configured a job that clones the application from GitHub, executes a Maven package build, generates the JAR, builds a Docker image, authenticates with Nexus Repository, and pushes the image to the private registry.

> Each build produces detailed logs, making it easy to identify and troubleshoot issues, this is what automates repetitive software delivery tasks that would otherwise be manual.

---

## Scene 6: Maven Build (30 seconds)

**Screen:** Show the successful Maven build logs.

**Narration**

> Maven handles dependency management and project packaging. Running the package phase compiles the Java application and generates a deployable JAR file. Automating this with Jenkins ensures every build follows the same standardized workflow.

---

## Scene 7: Docker Build (30 seconds)

**Screen:** Show the Dockerfile and `docker images` output.

**Narration**

> After the Maven build completes, Docker packages the application into a container image. Containerization keeps the application running consistently, regardless of where it's deployed.

---

## Scene 8: Nexus Repository (45 seconds)

**Screen:** Show the Nexus Repository web interface.

**Narration**

> Rather than storing images on a public registry, this project uses a private Docker Hosted Repository in Nexus. That gives better control over internal artifacts, proper version management, secure image storage, and a centralized distribution point for deployment pipelines.

---

## Scene 9: Challenges Encountered (90 seconds)

**Screen:** Show screenshots of Jenkins console output and terminal errors.

**Narration**

> Like most engineering projects, this one had real challenges: Docker permission errors, needing `sh` instead of `bash` in Alpine-based containers, Nexus Docker Registry configuration, registry authentication failures, port mapping issues, connection refused errors, HTTP versus HTTPS registry configuration, and Jenkins credential setup.

> Rather than making random changes, I followed a structured process: read the error carefully, identify the failing component, check the logs, confirm the configuration, and test one change at a time. That systematic approach is what actually resolved each issue, and it sharpened my troubleshooting skills more than any of the individual fixes did.

---

## Scene 10: Key Lessons (45 seconds)

**Screen:** Return to the README's Lessons Learned section.

**Narration**

> This project reinforced Continuous Integration, Pipeline as Code, Jenkins automation, the Maven build lifecycle, Docker containerization, artifact management, Linux administration, AWS infrastructure, networking, and technical troubleshooting.

> Beyond the individual tools, I came away with a much stronger sense of how they all integrate into one complete software delivery workflow.

---

## Scene 11: Conclusion (45 seconds)

**Screen:** Return to the GitHub repository homepage.

**Narration**

> Thank you for watching this project walkthrough.

> This repository includes detailed documentation covering setup, architecture, commands, troubleshooting, lessons learned, and project structure. If you're interested in discussing DevOps, Cloud Engineering, CI/CD, or Infrastructure Automation, feel free to connect with me on LinkedIn or explore the repository on GitHub.

> Thank you for your time.

---

## Recording Checklist

Record in this order: introduction slide, architecture diagram, AWS EC2 console, GitHub repository, Jenkins dashboard, Jenkins job configuration, successful build history, console output, `pom.xml`, `Dockerfile`, Docker images, Nexus Repository, troubleshooting documentation, lessons learned, and a final repository overview.

- Terminal font is readable and windows are zoomed appropriately.
- Sensitive information (credentials, tokens, EC2 IP if you'd rather not show it) is hidden.
- Every command executes successfully before recording.
- Jenkins pipeline runs cleanly end to end at least once beforehand.
- No unnecessary applications or notifications are visible during recording.

---

## Suggested Repository Assets

- Repository homepage
- Architecture diagram
- AWS EC2 dashboard and Security Group configuration
- SSH terminal session
- Jenkins dashboard, build history, and console output
- `Jenkinsfile`, `Dockerfile`, `pom.xml`
- `docker images` / `docker ps` output
- Nexus Repository dashboard, Docker Hosted Repository, and uploaded image
- README and troubleshooting documentation

---

## Presentation Tips

- Speak naturally rather than reading word-for-word.
- Explain *why* each tool is used, not just *what* it does.
- Keep terminal windows zoomed for readability.
- Highlight how the tools work together as one system, not as separate demos.
- When discussing a problem, explain both the cause and the solution, not just "then I fixed it."
- End with a brief summary of what you learned and what you plan to build next.

---

## Estimated Timeline

| Section | Approximate Duration |
|----------|----------------------|
| Introduction | 0:45 |
| Project Architecture | 1:00 |
| AWS Infrastructure | 0:45 |
| GitHub Repository | 0:30 |
| Jenkins Pipeline | 1:00 |
| Maven Build | 0:30 |
| Docker Build | 0:30 |
| Nexus Repository | 0:45 |
| Challenges Encountered | 1:30 |
| Key Lessons | 0:45 |
| Conclusion | 0:45 |

**Total Duration:** Approximately **8 minutes 45 seconds**

---

## Final Notes

This demonstration is meant to show more than a working pipeline, it's meant to show the reasoning behind each stage and the real troubleshooting that came with getting it working. The Challenges Encountered section gets the most time on purpose: it's usually the part that best demonstrates actual engineering judgment, not just following a tutorial.