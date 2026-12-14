# Docker and Jenkins CI/CD Website Deployment on AWS EC2

## 1. Project Overview

This project demonstrates how to automate static website deployment using GitHub, Jenkins, Docker, Apache HTTP Server (HTTPD), and AWS EC2.

The website source code is stored in GitHub. Jenkins retrieves the project and executes the pipeline. Docker builds an image using Apache HTTPD and deploys the website inside a container.

## 2. Technologies Used

- AWS EC2
- Ubuntu Linux
- Git and GitHub
- Jenkins
- Docker
- Apache HTTP Server (HTTPD)
- HTML

## 3. Project Architecture

GitHub → Jenkins → Docker Image → Docker Container → Apache HTTPD → Website

## 4. Project Files

| File | Purpose |
|---|---|
| index.html | Website source code |
| Jenkinsfile | Jenkins pipeline automation |
| Dockerfile | Instructions to build Docker image |
| README.md | Project documentation |

## 5. Dockerfile

```dockerfile
FROM httpd:latest

COPY index.html /usr/local/apache2/htdocs/index.html

EXPOSE 80
```

### Explanation

- FROM: Uses the official Apache HTTPD image.
- COPY: Copies the website into the Apache web directory.
- EXPOSE: Documents the container's listening port.

## 6. Jenkins Pipeline

The Jenkins pipeline performs the following tasks:

1. Retrieves the project from GitHub through Pipeline from SCM.
2. Checks the project files.
3. Builds the Docker image.
4. Removes the previous container if it exists.
5. Runs a new Docker container.

Docker image name: `mywebsite`

Docker container name: `mycontainer`

## 7. Docker Commands Used

Build Docker image:

```bash
docker build -t mywebsite .
```

Remove previous container:

```bash
docker rm -f mycontainer || true
```

Run Docker container:

```bash
docker run -d --name mycontainer -p 8082:80 mywebsite
```

Check running containers:

```bash
sudo docker ps
```

## 8. AWS EC2 Configuration

Jenkins and Docker are installed on an Ubuntu EC2 instance.

Required inbound ports:

| Port | Purpose |
|---|---|
| 22 | SSH access |
| 8080 | Jenkins web interface |
| 8082 | Website access |

## 9. Website Access

The Docker container runs Apache HTTPD on port 80 internally.

EC2 maps port 8082 to container port 80.

Website URL:

`http://YOUR_EC2_PUBLIC_IP:8082`

## 10. Project