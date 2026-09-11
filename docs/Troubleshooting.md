# Troubleshooting Guide

A collection of real-world issues encountered while building this Jenkins CI/CD pipeline on AWS EC2, along with their root causes, resolutions, and lessons learned.

Building a CI/CD pipeline isn't only about getting a successful build, it's also about understanding failures and learning how to diagnose and resolve them. Issues throughout this project involved Linux, Docker, Jenkins, Maven, Nexus Repository, GitHub integration, and networking. Each entry below includes symptoms, the error message, root cause, resolution, and the key lesson.

---

## Table of Contents

1. [Vim Could Not Save File](#issue-1-vim-could-not-save-file)
2. [Docker Permission Denied](#issue-2-docker-permission-denied)
3. [`/bin/bash` Not Found](#issue-3-binbash-not-found)
4. [Docker Registry Timeout](#issue-4-docker-registry-timeout)
5. [HTTP 404 Not Found](#issue-5-http-404-not-found)
6. [Empty Password](#issue-6-empty-password)
7. [Connection Refused](#issue-7-connection-refused)
8. [401 Unauthorized](#issue-8-401-unauthorized)
9. [Docker Port Mapping](#issue-9-docker-port-mapping)
10. [Jenkins Credentials](#issue-10-jenkins-credentials)
11. [General Debugging Strategy](#general-debugging-strategy)
12. [Key Takeaways](#key-takeaways)

---

## Issue 1: Vim Could Not Save File

**Error**
```text
E212: Can't open file for writing
```

**Symptoms:** attempting to save with `:wq` or `:wq!` resulted in an error.

**Root cause:** the current user didn't have write permission for the file or directory, common when editing system files without elevated privileges.

**Resolution:** open the file with elevated privileges when appropriate (`sudo vim <filename>`), or check ownership and permissions first with `ls -l <filename>` and adjust only when necessary.

**Lesson learned:** always verify file permissions before editing protected system files.

---

## Issue 2: Docker Permission Denied

**Error**
```text
permission denied while trying to connect to the Docker daemon socket
```

**Root cause:** the current user wasn't permitted to communicate with the Docker daemon.

**Resolution:** run the command with `sudo`, or add the user to the Docker group:
```bash
sudo usermod -aG docker $USER
```
Then sign out and back in for the new group membership to take effect.

**Lesson learned:** understanding Linux user permissions is essential when working with Docker.

---

## Issue 3: `/bin/bash` Not Found

**Error**
```text
exec: "/bin/bash": no such file or directory
```

**Root cause:** the container image was based on Alpine Linux, which typically includes `sh` instead of `bash`.

**Resolution:** use `docker exec -it <container> sh` instead of `docker exec -it <container> /bin/bash`.

**Lesson learned:** don't assume every container includes Bash, check the base image and use the shell it actually provides.

---

## Issue 4: Docker Registry Timeout

**Error**
```text
Client.Timeout exceeded while awaiting headers
```

**Root cause:** Jenkins couldn't establish a connection to the Docker Registry. Possible causes included closed security group ports, the registry not running, an incorrect registry port, or general network connectivity issues.

**Resolution:** verified the EC2 Security Group rules, Nexus container status, Docker port mappings, and the registry endpoint.

**Lesson learned:** when troubleshooting connectivity, first confirm the target service is actually running and listening on the expected port.

---

## Issue 5: HTTP 404 Not Found

**Error**
```text
404 Not Found
```
during `docker login`.

**Root cause:** the request was sent to an endpoint that wasn't configured as a Docker Registry.

**Resolution:** confirmed the correct Docker Hosted Repository configuration inside Nexus and verified the registry endpoint.

**Lesson learned:** a web interface being available doesn't automatically mean the Docker Registry endpoint is correctly configured.

---

## Issue 6: Empty Password

**Error**
```text
password is empty
```

**Root cause:** the password supplied to `docker login --password-stdin` was empty because Jenkins didn't provide the expected credential.

**Resolution:** reviewed the Jenkins Credentials configuration and confirmed the correct credential was referenced by the pipeline.

**Lesson learned:** before assuming an authentication issue, verify the pipeline is actually receiving the expected credentials.

---

## Issue 7: Connection Refused

**Error**
```text
connect: connection refused
```

**Root cause:** the registry service wasn't listening on the requested port.

**Resolution**
```bash
docker ps
sudo ss -tlnp
```
Restarted the Nexus container after correcting the port configuration.

**Lesson learned:** "connection refused" usually means no service is listening on the target port.

---

## Issue 8: 401 Unauthorized

**Error**
```text
401 Unauthorized
```

**Root cause:** authentication with the Docker Registry failed. Potential causes: incorrect username or password, insufficient permissions, or registry authentication configuration.

**Resolution:** verified the credentials stored in Jenkins and confirmed the account had permission to access the Docker Hosted Repository.

**Lesson learned:** investigate authentication failures by checking both the credentials and the registry's access controls.

---

## Issue 9: Docker Port Mapping

**Challenge:** initially, the Nexus container exposed only the web interface. The Docker Registry endpoint needed an additional port mapping.

**Resolution:** started the container with both required ports:
```bash
docker run -d \
--name nexus \
-p 8081:8081 \
-p 8083:8083 \
-v nexus-data:/nexus-data \
sonatype/nexus3
```
Verified with:
```bash
docker ps
sudo ss -tlnp | grep 8083
```

**Lesson learned:** exposing a container port (`-p host:container`) makes it reachable from outside the container, but the application inside must also be configured to actually use that port.

---

## Issue 10: Jenkins Credentials

**Challenge:** the pipeline needed access to external services like GitHub and Nexus.

**Resolution:** configured credentials under **Manage Jenkins → Credentials**, and referenced them within Jenkins jobs and pipelines rather than hardcoding usernames or passwords.

**Lesson learned:** secret management is a core part of secure CI/CD design.

---

## General Debugging Strategy

1. Read the complete error message.
2. Identify the failing stage.
3. Check service status.
4. Verify network connectivity.
5. Review logs.
6. Confirm configuration.
7. Test changes incrementally.
8. Re-run the pipeline after each fix.

Avoid making multiple changes at once, isolating one variable at a time makes it much easier to identify the true cause of an issue.

---

## Key Takeaways

Successful DevOps work involves far more than writing automation scripts. Practical engineering requires reading logs carefully, understanding Linux fundamentals, knowing how services communicate, managing credentials securely, diagnosing networking issues, verifying assumptions with evidence, and documenting solutions for future reference.

Each issue resolved during this project strengthened both technical knowledge and troubleshooting skills.

---

## Related Documentation

- `setup.md`
- `commands.md`
- `lessons-learned.md`
- `project-structure.md`