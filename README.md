#  Dockerized WAR Application Deployment on AWS EC2

## Overview
This project demonstrates the complete DevOps workflow of containerizing a Java WAR application using Docker and deploying it on AWS EC2. The application is packaged into a Docker image, pushed to Docker Hub, and then pulled and run on an EC2 instance.

---

##  Live Demo
http://13.217.232.183

---

##  Tech Stack
- Java (WAR Application)
- Apache Tomcat 9
- Docker
- AWS EC2 (Amazon Linux)
- Git & GitHub

---

##  Project Structure
docker-test/
│── Dockerfile
│── app.war





##  Docker Configuration

### 🔹 Dockerfile
```dockerfile
FROM tomcat:9.0
RUN rm -rf /usr/local/tomcat/webapps/*
COPY app.war /usr/local/tomcat/webapps/ROOT.war
 Docker Workflow
1. Build Image

docker build -t myapp .
2. Tag Image

docker tag myapp mehvish1517/myapp:latest
3. Push to Docker Hub

docker push mehvish1517/myapp:latest
 AWS EC2 Deployment
🔹 Step 1: Launch EC2 Instance
Instance Type: t3.micro

OS: Amazon Linux

Open Port: 80 (HTTP)

🔹 Step 2: Install Docker

sudo yum update -y
sudo yum install docker -y
sudo service docker start
sudo usermod -aG docker ec2-user
🔹 Step 3: Pull Docker Image

docker pull mehvish1517/myapp:latest
🔹 Step 4: Run Container

docker run -d -p 80:8080 --name kanakapp mehvish1517/myapp
Access Application
After deployment, open in browser:


http://13.217.232.183
Security Group Configuration
Allow inbound rule:

Type	Port	Source
HTTP	80	0.0.0.0/0
